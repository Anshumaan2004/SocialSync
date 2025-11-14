# Complete Make.com Workflow Configuration Guide

## Overview
This guide provides step-by-step instructions for setting up the complete Make.com workflow that integrates with your SocialSync MCP server.

## Workflow Architecture

```
┌─────────────────┐
│ 1. Webhook      │ ← Receives {userId, topic} from MCP
│    (Trigger)    │
└────────┬────────┘
         ▼
┌─────────────────┐
│ 2. Google Gemini│ ← Generates tweet content
│    (Module)     │
└────────┬────────┘
         ▼
┌─────────────────┐
│ 3. Set Variables│ ← Structures data for response
│    (Module)     │
└────────┬────────┘
         ▼
┌─────────────────┐
│ 4. HTTP Request │ → POST to MCP /preview endpoint
│    (Response)   │
└─────────────────┘
```

---

## Module 1: Webhook (Trigger)

**Type:** Webhooks > Custom webhook  
**Configuration:**

1. **Create a new webhook**
   - Click "Add module" → Search "Webhooks" → Select "Custom webhook"
   - Choose "Instant trigger"
   - Click "Save" (URL will be generated)

2. **Copy the webhook URL**
   - Copy the generated webhook URL
   - Example: `https://hook.eu2.make.com/1eb1chwrup26ks4lcwl9vayfj9imbbyb`
   - Update your MCP server `.env` file with this URL:
     ```
     MAKE_WEBHOOK_URL=https://hook.eu2.make.com/1eb1chwrup26ks4lcwl9vayfj9imbbyb
     ```

3. **Expected Input Structure:**
   ```json
   {
     "userId": "string",
     "topic": "string",
     "timestamp": "ISO 8601 datetime"
   }
   ```

4. **Test the webhook:**
   - Click "Run once"
   - Provide test data:
     ```json
     {
       "userId": "test_user",
       "topic": "Artificial Intelligence",
       "timestamp": "2025-11-02T16:00:00Z"
     }
     ```

---

## Module 2: Google Gemini (Content Generation)

**Type:** Google AI (Gemini) > Generate Content  
**Configuration:**

1. **Add Module:**
   - Click "Add module" after Webhook
   - Search "Google AI" or "Gemini" → Select "Generate Content"

2. **Connection Setup:**
   - If not connected, click "Add connection"
   - Enter your Google AI API key (Gemini API key)
     - Get your API key from: https://aistudio.google.com/apikey
   - Click "Save"

3. **Module Configuration:**
   - **Model:** `gemini-pro` or `gemini-1.5-pro` or `gemini-1.5-flash`
     - Recommended: `gemini-1.5-flash` (faster) or `gemini-1.5-pro` (better quality)
   - **Prompt:**
     ```
     You are a social media expert. Generate an engaging, concise tweet (max 280 characters) about the following topic. Include relevant hashtags naturally in the tweet. Return ONLY the tweet text, nothing else.
     
     Topic: {{1.topic}}
     User ID: {{1.userId}}
     ```
   - **Temperature:** `0.7` (creativity level)
   - **Max Output Tokens:** `150` (optional, limits response length)

4. **Output Mapping:**
   - The generated tweet will be in: `{{2.text}}` or `{{2.content}}`
   - Note: Gemini structure may vary. If `{{2.text}}` doesn't work, try `{{2.candidates[0].content.parts[0].text}}`

---

## Module 3: Set Variables (Data Structuring)

**Type:** Tools > Set Multiple Variables  
**Configuration:**

1. **Add Module:**
   - Click "Add module" after OpenAI
   - Search "Set Multiple Variables" → Select it

2. **Variable Setup:**
   Create the following variables:

   | Variable Name | Value | Description |
   |--------------|-------|-------------|
   | `userId` | `{{1.userId}}` | Original user ID from webhook |
   | `tweetText` | `{{2.choices[0].message.content}}` | Generated tweet content |
   | `topic` | `{{1.topic}}` | Original topic |
   | `timestamp` | `{{1.timestamp}}` | Request timestamp |

3. **Alternative (Simple):**
   - If you prefer, you can skip this module and reference values directly in the HTTP module using:
     - User ID: `{{1.userId}}`
     - Tweet: `{{2.choices[0].message.content}}`

---

## Module 4: HTTP Request (POST to MCP /preview)

**Type:** HTTP > Make an HTTP Request  
**Configuration:**

1. **Add Module:**
   - Click "Add module" after Set Variables (or OpenAI)
   - Search "HTTP" → Select "Make an HTTP Request"

2. **Connection Setup:**
   - Connection Type: **No authentication** (or Basic Auth if you add security later)

3. **Request Configuration:**

   **Method:** `POST`

   **URL:** 
   ```
   http://YOUR_SERVER_IP:8000/preview
   ```
   > ⚠️ **Important:** Replace `YOUR_SERVER_IP` with:
   - Your public server IP if deployed
   - Your local IP if testing locally (e.g., `http://192.168.1.100:8000/preview`)
   - Or use a service like ngrok for testing: `https://your-ngrok-url.ngrok.io/preview`

   **Headers:**
   ```json
   {
     "Content-Type": "application/json"
   }
   ```

   **Body Type:** `Raw`

   **Request Content (With Set Variables):**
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
   
   **Request Content (Without Set Variables - Direct Gemini Reference):**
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
   
   > **Note:** If `{{2.text}}` doesn't work, try:
   > - `{{2.candidates[0].content.parts[0].text}}`
   > - `{{2.response.text}}`
   > - Check the actual output structure in Make.com execution logs

4. **Error Handling (Optional):**
   - Enable "Handle errors" in the HTTP module
   - Add a filter to retry on specific status codes (500, 502, 503)

---

## Alternative: Simplified Workflow (3 Modules)

If you want a simpler workflow without the Set Variables module:

### Module 1: Webhook (Trigger)
Same as above.

### Module 2: Google Gemini (Content Generation)
Same as above.

### Module 3: HTTP Request (POST to /preview)
Use direct references:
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

> **Note:** If `{{2.text}}` doesn't work, check Gemini output structure and use the correct path (e.g., `{{2.candidates[0].content.parts[0].text}}`)

---

## Complete JSON Payload Examples

### Webhook Input (from MCP):
```json
{
  "userId": "user_12345",
  "topic": "Quantum Computing Breakthrough",
  "timestamp": "2025-11-02T16:30:00Z"
}
```

### Gemini Prompt Structure:
```
You are a social media expert. Generate an engaging, concise tweet (max 280 characters) about the following topic. Include relevant hashtags naturally in the tweet. Return ONLY the tweet text, nothing else.

Topic: Quantum Computing Breakthrough
User ID: user_12345
```

### Gemini Output (Example):
```json
{
  "text": "🚀 Quantum computers just solved a problem in minutes that would take classical computers 10,000 years! The future is here. #QuantumComputing #TechInnovation"
}
```

**Alternative Structure (if using structured output):**
```json
{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "🚀 Quantum computers just solved a problem in minutes that would take classical computers 10,000 years! The future is here. #QuantumComputing #TechInnovation"
          }
        ]
      }
    }
  ]
}
```

### HTTP POST to /preview:
```json
{
  "userId": "user_12345",
  "topic": "Quantum Computing Breakthrough",
  "articleLink": "",
  "drafts": [
    {
      "content": "🚀 Quantum computers just solved a problem in minutes that would take classical computers 10,000 years! The future is here. #QuantumComputing #TechInnovation",
      "hashtags": [],
      "mentions": []
    }
  ]
}
```

---

## Testing the Complete Workflow

### Step 1: Test Individual Modules
1. **Test Webhook:**
   - Click "Run once" on the webhook module
   - Provide test data and verify it's received

2. **Test Gemini:**
   - Click "Run once" on the Gemini module
   - Verify it generates a tweet
   - Check the output structure to confirm the correct path (e.g., `{{2.text}}` or `{{2.candidates[0].content.parts[0].text}}`)

3. **Test HTTP:**
   - Click "Run once" on the HTTP module
   - Check MCP server logs for the incoming request

### Step 2: Test End-to-End
1. **From MCP Server:**
   ```bash
   curl -X POST "http://localhost:8000/generate-content" \
     -H "Content-Type: application/json" \
     -d '{
       "userId": "test_user",
       "topic": "AI Innovation"
     }'
   ```

2. **Check Make.com Execution:**
   - Go to Make.com dashboard
   - Check "Executions" tab
   - Verify all modules executed successfully

3. **Check Drafts in MCP:**
   ```bash
   curl "http://localhost:8000/drafts/test_user"
   ```

---

## Troubleshooting

### Issue: Webhook returns 410 Gone
**Solution:** Activate the scenario in Make.com (toggle ON)

### Issue: Gemini module fails
**Solution:** 
- Verify API key is correct (get from https://aistudio.google.com/apikey)
- Check you have API quota available in Google AI Studio
- Ensure model name is correct (`gemini-pro`, `gemini-1.5-pro`, or `gemini-1.5-flash`)
- Verify the API key has access to Gemini API

### Issue: HTTP module fails to POST
**Solution:**
- Verify MCP server is running: `curl http://localhost:8000/health`
- Check server IP/URL is accessible from Make.com
- Verify firewall allows incoming connections on port 8000
- For local testing, use ngrok:
  ```bash
  ngrok http 8000
  # Use the HTTPS URL in Make.com HTTP module
  ```

### Issue: Drafts not appearing in MCP
**Solution:**
- Check Make.com execution logs
- Verify HTTP module received 200 response
- Check MCP server logs: `docker logs socialsync-mcp`
- Ensure `/preview` endpoint is accessible

---

## Advanced: Extracting Hashtags and Mentions

If you want to extract hashtags and mentions from the generated tweet:

### Add a Router Module (Optional):
After Gemini module, add:
- **Type:** Flow Control > Router
- **Routes:** 
  - Route 1: Extract hashtags (regex: `#\w+`)
  - Route 2: Extract mentions (regex: `@\w+`)

### Update Preview Request:
```json
{
  "userId": "{{1.userId}}",
  "drafts": [
    {
      "content": "{{2.choices[0].message.content}}",
      "hashtags": ["{{regex matches from hashtag route}}"],
      "mentions": ["{{regex matches from mention route}}"]
    }
  ]
}
```

---

## Workflow Summary

| Module | Type | Purpose | Input | Output |
|--------|------|---------|-------|--------|
| 1. Webhook | Trigger | Receive request from MCP | `{userId, topic, timestamp}` | Pass through |
| 2. Gemini | Action | Generate tweet | Topic | Tweet text |
| 3. Set Variables | Data | Structure data | All previous | Structured variables |
| 4. HTTP Request | Action | POST to MCP | Structured data | Response from MCP |

---

## Final Checklist

- [ ] Webhook module created and URL copied to `.env`
- [ ] Gemini module configured with API key
- [ ] HTTP module configured with correct MCP server URL
- [ ] Scenario activated in Make.com
- [ ] MCP server is running and accessible
- [ ] Test end-to-end workflow
- [ ] Verify drafts appear in `/drafts/{userId}` endpoint

---

## Quick Reference URLs

- **MCP Server Health:** `http://YOUR_SERVER:8000/health`
- **MCP Generate Content:** `POST http://YOUR_SERVER:8000/generate-content`
- **MCP Preview (receive from Make.com):** `POST http://YOUR_SERVER:8000/preview`
- **MCP Get Drafts:** `GET http://YOUR_SERVER:8000/drafts/{userId}`

---

**Your current webhook URL:** `https://hook.eu2.make.com/1eb1chwrup26ks4lcwl9vayfj9imbbyb`

