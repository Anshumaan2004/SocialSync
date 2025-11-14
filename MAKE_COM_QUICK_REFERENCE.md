# Make.com Workflow - Quick Reference Card

## 📋 Module-by-Module Configuration

### 🔵 Module 1: Webhook (Trigger)

**Module Type:** `Webhooks > Custom webhook`

**Settings:**
- ✅ Instant trigger
- Save to generate URL

**Output Data:**
- `{{1.userId}}` - User ID
- `{{1.topic}}` - Topic
- `{{1.numDrafts}}` - Number of drafts (1, 2, or 3)
- `{{1.timestamp}}` - Timestamp

> **Note:** For configuring dynamic number of drafts (1-3), see `MAKE_COM_NUMDRAFTS_SETUP.md`

**Your Webhook URL:**
```
https://hook.eu2.make.com/1eb1chwrup26ks4lcwl9vayfj9imbbyb
```

---

### 🟢 Module 2: Google Vertex AI Gemini (Content Generation)

**Module Type:** `Google Vertex AI > Generate Text` or `Chat`

**Connection:**
- Method: Service Account JSON (upload JSON key file)
- OR: OAuth (sign in with Google Cloud)
- Project ID: Your Google Cloud Project ID
- Region: e.g., `us-central1`, `us-east1`
- Get credentials from: https://console.cloud.google.com/iam-admin/serviceaccounts
- Enable Vertex AI API: https://console.cloud.google.com/apis/library/aiplatform.googleapis.com

**Configuration:**
- **Model:** `gemini-1.5-flash` (fast) or `gemini-1.5-pro` (quality)
- **Prompt (Single Tweet):**
  ```
  You are a social media expert. Generate an engaging, concise tweet (max 280 characters) about the following topic. Include relevant hashtags naturally in the tweet. Return ONLY the tweet text, nothing else.
  
  Topic: {{1.topic}}
  User ID: {{1.userId}}
  ```
- **Prompt (Multiple Drafts - 1-3):**
  > See `MAKE_COM_NUMDRAFTS_SETUP.md` for full configuration
  ```
  Generate exactly {{1.numDrafts}} tweet drafts as JSON array: [{"content": "text", "hashtags": ["tag"], "mentions": []}]. Topic: {{1.topic}}
  ```

**Other Settings:**
- Temperature: `0.7`
- Max Output Tokens: `150` (optional)

**Output Data:**
- `{{2.text}}` - Generated tweet text (most common)
- Alternative paths if needed:
  - `{{2.candidates[0].content.parts[0].text}}`
  - `{{2.response.text}}`
- **Important:** Check Make.com execution output to confirm the correct path

---

### 🟡 Module 3: Set Variables (Optional - Data Structuring)

**Module Type:** `Tools > Set Multiple Variables`

**Variables:**
| Name | Value |
|------|-------|
| `userId` | `{{1.userId}}` |
| `tweetText` | `{{2.text}}` |
| `topic` | `{{1.topic}}` |
| `timestamp` | `{{1.timestamp}}` |

**Output Data:**
- `{{3.userId}}`
- `{{3.tweetText}}`
- `{{3.topic}}`
- `{{3.timestamp}}`

> **Note:** 
> - Use `{{2.text}}` for Gemini output (check execution logs if it doesn't work)
> - You can skip this module and reference directly from modules 1 and 2 in the HTTP module.

---

### 🔴 Module 4: HTTP Request (POST to MCP)

**Module Type:** `HTTP > Make an HTTP Request`

**Method:** `POST`

**URL:**
```
http://YOUR_SERVER_IP:8000/preview
```
> Replace `YOUR_SERVER_IP` with your actual server IP or use ngrok URL for local testing

**Headers:**
```json
{
  "Content-Type": "application/json"
}
```

**Body Type:** `Raw`

**Request Body (With Set Variables):**
```json
{
  "userId": "{{3.userId}}",
  "topic": "{{3.topic}}",
  "articleLink": "",
  "drafts": [
    {
      "content": "{{3.tweetText}}",
      "hashtags": [],
      "mentions": []
    }
  ]
}
```

**Request Body (Without Set Variables - Direct Gemini References):**
```json
{
  "userId": "{{1.userId}}",
  "topic": "{{1.topic}}",
  "articleLink": "",
  "drafts": [
    {
      "content": "{{2.text}}",
      "hashtags": [],
      "mentions": []
    }
  ]
}
```

> **Note:** If `{{2.text}}` doesn't work, check Gemini output structure in Make.com execution logs and use:
> - `{{2.candidates[0].content.parts[0].text}}`
> - `{{2.response.text}}`

**Expected Response:**
- Status: `200 OK`
- Body: `{"success": true, "message": "Tweet drafts stored successfully"}`

---

## 🎯 Simplified 3-Module Workflow

If you want to skip the Set Variables module:

1. **Webhook** → Receives `{userId, topic}`
2. **Gemini** → Generates tweet from topic
3. **HTTP Request** → POSTs directly to MCP using `{{1.*}}` and `{{2.text}}` references

---

## 🧪 Testing Commands

### Test Webhook Directly:
```bash
curl -X POST "https://hook.eu2.make.com/1eb1chwrup26ks4lcwl9vayfj9imbbyb" \
  -H "Content-Type: application/json" \
  -d '{"userId":"test","topic":"AI Innovation"}'
```

### Test MCP Generate:
```bash
curl -X POST "http://localhost:8000/generate-content" \
  -H "Content-Type: application/json" \
  -d '{"userId":"test_user","topic":"Technology Trends"}'
```

### Check Drafts:
```bash
curl "http://localhost:8000/drafts/test_user"
```

---

## ✅ Checklist

- [ ] Module 1: Webhook created and URL copied
- [ ] Module 2: Gemini configured with API key
- [ ] Module 3: (Optional) Set Variables configured
- [ ] Module 4: HTTP module pointing to MCP server
- [ ] Scenario activated in Make.com
- [ ] MCP server accessible from Make.com
- [ ] Test end-to-end workflow

---

## 🚨 Common Issues

**Webhook 410 Gone:** Scenario not activated → Toggle ON in Make.com

**Vertex AI Error:** 
- Check service account permissions (needs "Vertex AI User" role)
- Verify Project ID and Region are correct
- Ensure Vertex AI API is enabled in GCP
- Check JSON key file is valid

**HTTP 500:** Check MCP server is running and URL is correct

**No Drafts:** Verify HTTP module executed successfully in Make.com execution logs

---

## 📍 Reference Links

- **Full Guide:** `MAKE_COM_COMPLETE_WORKFLOW.md`
- **MCP Server Health:** `http://YOUR_SERVER:8000/health`
- **Webhook URL:** `https://hook.eu2.make.com/1eb1chwrup26ks4lcwl9vayfj9imbbyb`

