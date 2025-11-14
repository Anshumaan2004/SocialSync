# ⚠️ Make.com Workflow Update Required

## 🎯 What Needs to Be Updated

Your Make.com workflow needs to be updated to support the **dynamic number of tweet drafts (1-3)** feature.

---

## ✅ What's Already Done

- ✅ Backend accepts `numDrafts` parameter (1-3)
- ✅ Backend sends `numDrafts` to Make.com webhook
- ✅ Frontend UI has dropdown to select 1, 2, or 3 drafts
- ✅ Frontend sends `numDrafts` in API requests

---

## 🔧 What Needs to Be Updated in Make.com

### 1. Update Gemini Prompt

**Current Prompt (Hardcoded to 3 tweets):**
```
Generate 3 engaging tweets...
```

**Updated Prompt (Dynamic):**
```
Generate exactly {{1.numDrafts}} engaging tweet drafts about: {{1.topic}}

Each tweet must be under 280 characters, include relevant emojis and hashtags.

Return ONLY a valid JSON array in this format:
[
  {
    "content": "Tweet text here 🎯",
    "hashtags": ["Tag1", "Tag2"],
    "mentions": []
  },
  {
    "content": "Another tweet...",
    "hashtags": ["Tag3"],
    "mentions": []
  }
]

Generate exactly {{1.numDrafts}} tweets. Return ONLY the JSON array, nothing else.
```

**Key Changes:**
- Use `{{1.numDrafts}}` instead of hardcoded "3"
- Request JSON array format (not plain text)
- Emphasize "exactly {{1.numDrafts}} tweets"

---

### 2. Add JSON Parser Module

**Why:** Gemini will return a JSON array string that needs to be parsed.

**Module Type:** `JSON > Parse JSON`

**Configuration:**
- **JSON String:** `{{2.text}}` (or check your Gemini output structure)
- **Output:** Parsed array accessible as `{{3}}` or `{{3[0]}}`, `{{3[1]}}`, etc.

**Alternative:** If Gemini's output path is different, check Make.com execution logs:
- Might be: `{{2.candidates[0].content.parts[0].text}}`
- Or: `{{2.response.text}}`

---

### 3. Update HTTP Module (Send to /preview)

**Current Configuration (Hardcoded):**
```json
{
  "userId": "{{1.userId}}",
  "topic": "{{1.topic}}",
  "articleLink": "",
  "drafts": [
    "{{tweet1}}",
    "{{tweet2}}",
    "{{tweet3}}"
  ]
}
```

**Updated Configuration (Dynamic):**

**Option A: Direct Array Reference (Simplest)**
```json
{
  "userId": "{{1.userId}}",
  "topic": "{{1.topic}}",
  "articleLink": "",
  "drafts": {{3}}
}
```
*Where `{{3}}` is the parsed JSON array from the JSON Parser module*

**Option B: Using Iterator + Aggregator (If needed)**

If direct reference doesn't work:
1. Add **Iterator** module after JSON Parser
2. Iterate over `{{3}}` array
3. Use **Aggregator** in HTTP module to collect drafts
4. Reference `{{drafts}}` in HTTP body

---

## 📋 Step-by-Step Instructions

### Quick Update Steps:

1. **Open your Make.com scenario**

2. **Update Gemini Module:**
   - Find the Gemini/Vertex AI module
   - Update the prompt to use `{{1.numDrafts}}`
   - Request JSON array format
   - See example prompt above

3. **Add JSON Parser Module:**
   - Add `JSON > Parse JSON` module after Gemini
   - Set JSON string to `{{2.text}}` (or correct path)
   - Verify output shows parsed array

4. **Update HTTP Module:**
   - Find the HTTP module that POSTs to `/preview`
   - Update body to use `{{3}}` (parsed array) instead of hardcoded drafts
   - Or use iterator/aggregator if needed

5. **Test the Workflow:**
   - Save and activate scenario
   - Test with `numDrafts: 1`
   - Test with `numDrafts: 2`
   - Test with `numDrafts: 3`
   - Verify correct number of drafts received in MCP

---

## 📚 Full Documentation

For detailed configuration instructions, see:
- **`MAKE_COM_NUMDRAFTS_SETUP.md`** - Complete step-by-step guide
- **`GEMINI_SETUP_GUIDE.md`** - Gemini configuration reference
- **`MAKE_COM_QUICK_REFERENCE.md`** - Quick reference card

---

## 🧪 Testing

### Test Command:

```bash
curl -X POST "https://hook.YOUR_MAKE.COM_WEBHOOK" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "test_user",
    "topic": "AI Innovation",
    "numDrafts": 2
  }'
```

**Expected:**
- Make.com receives webhook with `numDrafts: 2`
- Gemini generates 2 tweets as JSON array
- HTTP module sends 2 drafts to `/preview`
- MCP stores 2 drafts
- Frontend displays 2 draft cards

---

## ✅ Checklist

- [ ] Gemini prompt updated to use `{{1.numDrafts}}`
- [ ] Gemini prompt requests JSON array format
- [ ] JSON Parser module added and configured
- [ ] HTTP module body updated to use dynamic drafts array
- [ ] Tested with `numDrafts: 1`
- [ ] Tested with `numDrafts: 2`
- [ ] Tested with `numDrafts: 3`
- [ ] Verified MCP receives correct number of drafts

---

## 🚨 Common Issues

**Issue:** Gemini doesn't return valid JSON
- **Fix:** Update prompt to emphasize "Return ONLY JSON array, nothing else"
- Add examples in prompt

**Issue:** JSON Parser fails
- **Fix:** Check Gemini output structure in Make.com execution logs
- Verify correct path (might be `{{2.candidates[0].content.parts[0].text}}`)

**Issue:** Wrong number of drafts
- **Fix:** Verify `{{1.numDrafts}}` is in prompt
- Check Gemini output matches requested number

---

**Once Make.com is updated, the complete workflow will work end-to-end! 🚀**




