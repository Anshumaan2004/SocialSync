# Make.com Configuration: Dynamic Number of Tweet Drafts

## 🎯 Overview

This guide explains how to configure your Make.com workflow to generate **1, 2, or 3 tweet drafts** based on the `numDrafts` parameter sent from the frontend.

---

## 📋 Updated Workflow Structure

```
┌─────────────────┐
│  Custom Webhook │ ← Receives {userId, topic, numDrafts}
│  (Trigger)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Google Gemini  │ ← Generates numDrafts tweets as JSON array
│  (Generate)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  JSON Parser    │ ← Parses Gemini's JSON response
│  (Parse JSON)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Iterator       │ ← Iterates over parsed drafts array
│  (Array)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  HTTP Request   │ → POST to /preview with dynamic drafts array
│  (Aggregator)   │
└─────────────────┘
```

---

## 🔧 Step-by-Step Configuration

### Step 1: Webhook Trigger (Module 1)

**Module Type:** `Webhooks > Custom webhook`

**Settings:**
- ✅ Instant trigger
- Method: POST

**Expected Input:**
```json
{
  "userId": "user123",
  "topic": "AI in Healthcare",
  "numDrafts": 3,
  "timestamp": "2025-01-15T10:00:00Z"
}
```

**Output Data:**
- `{{1.userId}}` - User ID
- `{{1.topic}}` - Topic
- `{{1.numDrafts}}` - Number of drafts (1, 2, or 3)
- `{{1.timestamp}}` - Timestamp

---

### Step 2: Google Gemini Module (Module 2)

**Module Type:** `Google AI (Gemini) > Generate Content`  
**OR** `Google Vertex AI (Gemini) > Generate Text`

**Connection:**
- Add your Google AI API key or Vertex AI service account

**Model Selection:**
- `gemini-1.5-flash` (recommended for speed)
- `gemini-1.5-pro` (better quality)
- `gemini-pro` (legacy)

**Prompt Configuration:**

```
You are a social media expert. Generate exactly {{1.numDrafts}} engaging tweet drafts about the following topic. 

Topic: {{1.topic}}

Requirements:
- Each tweet must be under 280 characters
- Include relevant emojis and hashtags naturally
- Each tweet should be unique and engaging
- Return ONLY a valid JSON array, nothing else

Return format (JSON array):
[
  {
    "content": "Tweet text here with emojis 🎯",
    "hashtags": ["Tag1", "Tag2"],
    "mentions": []
  },
  {
    "content": "Another tweet variation...",
    "hashtags": ["Tag3"],
    "mentions": []
  }
]

Generate exactly {{1.numDrafts}} tweets in this format. Return ONLY the JSON array.
```

**Important Settings:**
- **Temperature:** `0.7` (balance creativity and consistency)
- **Max Output Tokens:** `1000` (enough for 3 tweets with formatting)

**Output:**
- `{{2.text}}` - Contains the JSON array string (most common)
- Alternative: `{{2.candidates[0].content.parts[0].text}}` (check your output structure)

---

### Step 3: JSON Parser Module (Module 3)

**Module Type:** `JSON > Parse JSON`

**JSON String:**
```
{{2.text}}
```

**Note:** If `{{2.text}}` doesn't work, try:
- `{{2.candidates[0].content.parts[0].text}}`
- `{{2.response.text}}`
- Check Make.com execution logs to find the correct path

**Output:**
- `{{3[0]}}` - First draft object
- `{{3[1]}}` - Second draft object (if numDrafts >= 2)
- `{{3[2]}}` - Third draft object (if numDrafts >= 3)
- `{{3.length}}` - Number of drafts parsed

**Each draft object contains:**
- `{{3[0].content}}` - Tweet text
- `{{3[0].hashtags}}` - Array of hashtags
- `{{3[0].mentions}}` - Array of mentions

---

### Step 4: Iterator Module (Module 4)

**Module Type:** `Iterator > Array Iterator`

**Array:**
```
{{3}}
```

This iterates over the parsed JSON array from Gemini.

**Output per iteration:**
- `{{4.content}}` - Current tweet content
- `{{4.hashtags}}` - Current tweet hashtags
- `{{4.mentions}}` - Current tweet mentions
- `{{4.$}}` - Current index (0, 1, 2, ...)

---

### Step 5: HTTP Request Module (Module 5)

**Module Type:** `HTTP > Make an HTTP Request`

**Method:** `POST`

**URL:**
```
http://YOUR_SERVER_IP:8000/preview
```
Replace with your actual server URL (or ngrok URL for local testing)

**Headers:**
```json
{
  "Content-Type": "application/json"
}
```

**Body Type:** `Raw` (JSON)

**Request Body:**

For Make.com to aggregate the iterator results, you need to use an **Aggregator**:

1. **Right-click on the HTTP module**
2. **Select "Aggregator"** (or enable aggregation in module settings)
3. **Set aggregation type:** "Array"
4. **Set variable name:** `drafts`

**Body Configuration:**

```json
{
  "userId": "{{1.userId}}",
  "topic": "{{1.topic}}",
  "articleLink": "{{articleLink}}",
  "drafts": {{drafts}}
}
```

**Building the drafts array with Iterator + Aggregator:**

In the Iterator module (Module 4), structure the output:

**In Iterator's output mapping:**
- Create a variable mapping that outputs:
  ```json
  {
    "content": "{{4.content}}",
    "hashtags": {{4.hashtags}},
    "mentions": {{4.mentions}}
  }
  ```

**In HTTP Module Aggregator Settings:**
- **Variable Name:** `drafts`
- **Aggregation Type:** `Array`
- This collects all iterator outputs into a single array

**Final HTTP Body:**
```json
{
  "userId": "{{1.userId}}",
  "topic": "{{1.topic}}",
  "articleLink": "",
  "drafts": {{drafts}}
}
```

---

## 🔄 Alternative: Simpler Approach (Without Iterator)

If Make.com's iterator/aggregator is complex, you can use a simpler approach:

### Option A: Direct Array Reference (If Gemini returns clean JSON)

**HTTP Module Body:**
```json
{
  "userId": "{{1.userId}}",
  "topic": "{{1.topic}}",
  "articleLink": "",
  "drafts": {{3}}
}
```

This works if Gemini's JSON output is directly parseable and the JSON parser outputs the array correctly.

### Option B: Use Set Variables to Build Array

**Add a "Set Variables" module after JSON Parser:**

**Variables:**
- `userId` = `{{1.userId}}`
- `topic` = `{{1.topic}}`
- `drafts` = `{{3}}`

**HTTP Module Body:**
```json
{
  "userId": "{{4.userId}}",
  "topic": "{{4.topic}}",
  "articleLink": "",
  "drafts": {{4.drafts}}
}
```

---

## 🧪 Testing the Workflow

### Test 1: Test with 1 Draft

```bash
curl -X POST "https://hook.YOUR_MAKE.COM_WEBHOOK" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "test_user",
    "topic": "Artificial Intelligence",
    "numDrafts": 1
  }'
```

**Expected:**
- Gemini generates 1 tweet
- JSON parser extracts 1 draft
- HTTP sends 1 draft to `/preview`

### Test 2: Test with 3 Drafts

```bash
curl -X POST "https://hook.YOUR_MAKE.COM_WEBHOOK" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "test_user",
    "topic": "Artificial Intelligence",
    "numDrafts": 3
  }'
```

**Expected:**
- Gemini generates 3 tweets
- JSON parser extracts 3 drafts
- HTTP sends 3 drafts to `/preview`

### Test 3: Verify MCP Receives Drafts

```bash
curl "http://localhost:8000/drafts/test_user"
```

**Expected Response:**
```json
{
  "success": true,
  "drafts": [
    {
      "content": "Tweet 1...",
      "hashtags": ["Tag1"],
      "mentions": []
    },
    {
      "content": "Tweet 2...",
      "hashtags": ["Tag2"],
      "mentions": []
    },
    {
      "content": "Tweet 3...",
      "hashtags": ["Tag3"],
      "mentions": []
    }
  ],
  "topic": "Artificial Intelligence",
  "articleLink": ""
}
```

---

## 🚨 Troubleshooting

### Issue: Gemini doesn't return valid JSON

**Solution:**
1. Update the prompt to emphasize "Return ONLY the JSON array, nothing else"
2. Add examples in the prompt showing the exact format
3. Consider using a "Text Parser" module to extract JSON from Gemini's response if it includes extra text

**Improved Prompt:**
```
Generate exactly {{1.numDrafts}} tweet drafts as JSON.

CRITICAL: Return ONLY a valid JSON array. No text before or after. No markdown. Just the array.

Example format:
[{"content":"Tweet 1","hashtags":["Tag1"],"mentions":[]},{"content":"Tweet 2","hashtags":["Tag2"],"mentions":[]}]

Topic: {{1.topic}}
Generate exactly {{1.numDrafts}} tweets.
```

### Issue: JSON Parser fails

**Solution:**
1. Check Gemini output in Make.com execution logs
2. Look for any extra text before/after the JSON
3. Use "Text Parser" or "Regex" module to extract just the JSON portion
4. Add error handling in Make.com

### Issue: Iterator/Aggregator not working

**Solution:**
1. Use the simpler approach (Option A or B above)
2. Verify the JSON parser outputs an array correctly
3. Check Make.com documentation for your specific version's aggregator syntax

### Issue: Wrong number of drafts generated

**Solution:**
1. Verify `{{1.numDrafts}}` is being passed correctly in the prompt
2. Check Gemini output - it should generate exactly the requested number
3. Add validation in the prompt: "Generate EXACTLY {{1.numDrafts}} tweets, no more, no less"

---

## 📝 Complete Example: Gemini Prompt

Here's a complete, tested prompt template:

```
You are a social media expert. Generate exactly {{1.numDrafts}} unique, engaging tweet drafts about the following topic.

Topic: {{1.topic}}

Requirements:
- Each tweet must be under 280 characters
- Include 1-3 relevant hashtags per tweet
- Include emojis where appropriate (1-2 per tweet)
- Each tweet should have a different angle/approach
- Make tweets engaging and shareable

CRITICAL INSTRUCTIONS:
- Return ONLY a valid JSON array
- No markdown, no text before or after
- No code blocks, just the raw JSON array
- Generate EXACTLY {{1.numDrafts}} tweets

Format (JSON array):
[
  {
    "content": "Tweet text with emojis 🎯 #Hashtag",
    "hashtags": ["Hashtag1", "Hashtag2"],
    "mentions": []
  }
]

Topic: {{1.topic}}
Number of tweets needed: {{1.numDrafts}}

Return the JSON array now:
```

---

## ✅ Checklist

- [ ] Webhook receives `numDrafts` parameter
- [ ] Gemini prompt includes `{{1.numDrafts}}`
- [ ] Gemini prompt requests JSON array format
- [ ] JSON Parser module configured correctly
- [ ] JSON Parser outputs array successfully
- [ ] HTTP module body includes dynamic `drafts` array
- [ ] Tested with `numDrafts: 1`
- [ ] Tested with `numDrafts: 2`
- [ ] Tested with `numDrafts: 3`
- [ ] MCP receives correct number of drafts
- [ ] Frontend displays correct number of drafts

---

## 🎯 Quick Reference

### Key Make.com Variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `{{1.userId}}` | User ID from webhook | `user123` |
| `{{1.topic}}` | Topic from webhook | `AI in Healthcare` |
| `{{1.numDrafts}}` | Number of drafts (1-3) | `3` |
| `{{2.text}}` | Gemini's JSON response | `[{"content":"..."}]` |
| `{{3}}` | Parsed JSON array | Array of draft objects |
| `{{3[0]}}` | First draft | `{content: "...", ...}` |
| `{{drafts}}` | Aggregated drafts array | Final array for HTTP |

---

## 🔗 Related Documentation

- **GEMINI_SETUP_GUIDE.md** - General Gemini setup
- **MAKE_COM_QUICK_REFERENCE.md** - Quick reference for Make.com modules
- **MAKE_COM_INTEGRATION.md** - Overall integration guide

---

**Your Make.com workflow is now configured to generate 1, 2, or 3 tweet drafts dynamically! 🚀**




