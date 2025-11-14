# 🔗 Make.com Webhook Integration - Setup Complete

## ✅ Webhook Connected

Your Make.com webhook has been integrated into the MCP server!

**Webhook URL**: `https://hook.us2.make.com/tx6tv1zi5n2osbw4niptjhmgk4z2799k`

This webhook is now configured in your `.env` file and the server will use it when calling `/generate-content`.

## 📋 Make.com Scenario Setup

To complete the integration, configure your Make.com scenario as follows:

### Scenario Structure

```
┌─────────────────┐
│  Custom Webhook │ ← Receives {userId, topic}
│  (Trigger)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  OpenAI GPT-4   │ ← Generates content
│  (or Claude)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Format Data    │ ← Structures response
│  (Set variables)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  HTTP Request   │ → POST to your MCP server
│  (Response)     │   http://your-mcp:8000/preview
└─────────────────┘
```

### Step 1: Configure Webhook Trigger

1. In Make.com, create a new scenario
2. Add **Custom webhook** as the trigger
3. Choose **"Custom webhook"** → **"Instant trigger"**
4. The webhook URL is: `https://hook.us2.make.com/tx6tv1zi5n2osbw4niptjhmgk4z2799k`
5. **This URL is your trigger** - Make.com will listen here

### Step 2: Add OpenAI Module

1. Add **OpenAI** module after the webhook
2. Choose **"Create a chat completion"**
3. Configure:
   - **Model**: `gpt-4` or `gpt-3.5-turbo`
   - **Messages**: 
     ```
     Role: user
     Content: Generate 3 engaging tweet drafts about: {{1.topic}}
     
     Format each draft as JSON with:
     - content: the tweet text
     - hashtags: array of 2-3 relevant hashtags
     - mentions: array of relevant @mentions (optional)
     ```
   - **Response format**: JSON

### Step 3: Parse OpenAI Response

1. Add **JSON parser** or **Set variables** module
2. Extract the generated content
3. Format into the required structure:

```json
{
  "userId": "{{1.userId}}",
  "topic": "{{1.topic}}",
  "articleLink": "https://example.com/article",
  "drafts": [
    {
      "content": "Tweet draft 1 content",
      "hashtags": ["Hashtag1", "Hashtag2"],
      "mentions": []
    },
    {
      "content": "Tweet draft 2 content",
      "hashtags": ["Hashtag3"],
      "mentions": ["@mention"]
    },
    {
      "content": "Tweet draft 3 content",
      "hashtags": ["Hashtag4", "Hashtag5"],
      "mentions": []
    }
  ]
}
```

### Step 4: HTTP Request (Send to MCP)

1. Add **HTTP > Make a request** module
2. Configure:
   - **Method**: `POST`
   - **URL**: `http://your-mcp-server:8000/preview`
     - If local: `http://localhost:8000/preview`
     - If deployed: `https://your-domain.com/preview`
   - **Headers**:
     ```
     Content-Type: application/json
     ```
   - **Body type**: JSON
   - **Body**: The formatted data from step 3

### Step 5: Activate Scenario

1. Click **"Save"** on your scenario
2. Click **"Activate"** to turn it on
3. The webhook is now listening!

## 🔄 Complete Flow

### 1. User Triggers Content Generation

```
Frontend → POST /generate-content
{
  "userId": "user123",
  "topic": "Artificial Intelligence"
}
```

### 2. MCP Calls Make.com

```
MCP → POST https://hook.us2.make.com/tx6tv1zi5n2osbw4niptjhmgk4z2799k
{
  "userId": "user123",
  "topic": "Artificial Intelligence",
  "timestamp": "2025-11-02T12:00:00Z"
}
```

### 3. Make.com Generates Content

- OpenAI creates 3 tweet drafts
- Formats with hashtags and mentions

### 4. Make.com Sends Back to MCP

```
Make.com → POST http://your-mcp:8000/preview
{
  "userId": "user123",
  "topic": "Artificial Intelligence",
  "articleLink": "https://example.com/article",
  "drafts": [
    {
      "content": "...",
      "hashtags": ["AI", "Tech"],
      "mentions": []
    },
    // ... more drafts
  ]
}
```

### 5. Frontend Polls for Drafts

```
Frontend → GET /drafts/user123
Response: {success: true, drafts: [...]}
```

## 🧪 Testing the Integration

### Test 1: Direct Make.com Webhook

```bash
curl -X POST "https://hook.us2.make.com/tx6tv1zi5n2osbw4niptjhmgk4z2799k" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "test_user",
    "topic": "Test Topic"
  }'
```

**Expected**: Make.com scenario should trigger and run

### Test 2: Via MCP Server

```bash
curl -X POST "http://localhost:8000/generate-content" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "production_user",
    "topic": "Technology Trends"
  }'
```

**Expected**: 
- MCP calls Make.com webhook
- Make.com generates content
- Make.com POSTs to `/preview`
- Drafts stored in MCP

### Test 3: Check Drafts

```bash
curl "http://localhost:8000/drafts/production_user"
```

**Expected**: Returns the drafts sent by Make.com

## ⚙️ Configuration

### Current Setup

**`.env` file contains:**
```env
MAKE_WEBHOOK_URL=https://hook.us2.make.com/tx6tv1zi5n2osbw4niptjhmgk4z2799k
```

### For Make.com Response

**Make.com must POST to:**
```
http://localhost:8000/preview  (local development)
or
https://your-deployed-server.com/preview  (production)
```

## 🔧 Troubleshooting

### Issue: "There is no scenario listening for this webhook"
**Solution**: 
- Activate your Make.com scenario
- Check if scenario is saved
- Verify webhook URL is correct

### Issue: MCP receives webhook but no drafts
**Solution**:
- Check Make.com scenario execution logs
- Verify HTTP request module is configured correctly
- Check MCP server logs: `docker logs socialsync-mcp`

### Issue: Timeout waiting for drafts
**Solution**:
- Make.com scenarios might take time
- Increase polling timeout in frontend
- Check Make.com scenario is running

## 📝 Important Notes

1. **Make.com Webhook URL**: Your trigger endpoint
   - `https://hook.us2.make.com/tx6tv1zi5n2osbw4niptjhmgk4z2799k`

2. **MCP Preview Endpoint**: Where Make.com sends drafts
   - `http://localhost:8000/preview` (local)
   - Update to your production URL when deployed

3. **Server Restart**: MCP server has been restarted with new webhook URL

4. **CORS**: Make sure your Make.com scenario can reach your MCP server
   - For local testing, use ngrok or similar
   - For production, use your public server URL

## ✅ Status

- ✅ Webhook URL configured in `.env`
- ✅ Server restarted with new configuration
- ✅ Ready for Make.com scenario activation

**Next Step**: Activate your Make.com scenario and test the complete flow!

