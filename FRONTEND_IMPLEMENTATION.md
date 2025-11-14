# 🎨 Frontend Implementation Guide

## Frontend Architecture

```
┌─────────────────────────────────────────────────────┐
│              Frontend (Replit/React)                │
│                                                      │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐    │
│  │  Connect   │  │  Generate  │  │   Preview  │    │
│  │  X Account │  │  Content   │  │  & Approve │    │
│  └────────────┘  └────────────┘  └────────────┘    │
│                                                      │
└──────────────────┬──────────────────────────────────┘
                   │
                   │ HTTP Requests
                   ▼
┌─────────────────────────────────────────────────────┐
│         SocialSync MCP Server (FastAPI)            │
│         http://your-server:8000                     │
└──────────────────┬──────────────────────────────────┘
                   │
         ┌─────────┴─────────┐
         │                   │
         ▼                   ▼
  ┌─────────────┐    ┌──────────────┐
  │  Make.com   │    │  X (Twitter) │
  │  Webhooks   │    │  API         │
  └─────────────┘    └──────────────┘
```

## Frontend Components

### 1. **Connect X Account Page**
- User enters X API credentials
- Calls `/connect-x` endpoint
- Stores credentials securely

### 2. **Generate Content Page**
- User enters topic
- Calls `/generate-content`
- Shows loading state
- Waits for Make.com response

### 3. **Preview Drafts Page**
- Displays tweet drafts from Make.com
- User can select preferred draft
- Shows preview with hashtags/mentions

### 4. **Approve & Post Page**
- User confirms selection
- Calls `/approve` endpoint
- Shows success with tweet URL

### 5. **Analytics Dashboard**
- Calls `/analytics/{userId}`
- Displays tweet metrics
- Charts for engagement

### 6. **History Page**
- Calls `/history/{userId}`
- Shows all posted tweets
- Links to X (Twitter)

## Implementation Examples

### React/Next.js Example

```jsx
// components/ConnectX.jsx
import { useState } from 'react';

export default function ConnectX() {
  const [credentials, setCredentials] = useState({
    userId: '',
    apiKey: '',
    apiSecret: '',
    accessToken: '',
    accessSecret: '',
    bearerToken: ''
  });
  
  const [loading, setLoading] = useState(false);

  const handleConnect = async (e) => {
    e.preventDefault();
    setLoading(true);
    
    try {
      const response = await fetch('http://your-server:8000/connect-x', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          userId: credentials.userId,
          apiKey: credentials.apiKey,
          apiSecret: credentials.apiSecret,
          accessToken: credentials.accessToken,
          accessSecret: credentials.accessSecret,
          bearerToken: credentials.bearerToken
        })
      });
      
      const data = await response.json();
      if (data.success) {
        alert('X account connected successfully!');
      }
    } catch (error) {
      alert('Error connecting account');
    } finally {
      setLoading(false);
    }
  };

  return (
    <form onSubmit={handleConnect}>
      <input
        placeholder="User ID"
        value={credentials.userId}
        onChange={(e) => setCredentials({...credentials, userId: e.target.value})}
      />
      <input
        placeholder="API Key"
        value={credentials.apiKey}
        onChange={(e) => setCredentials({...credentials, apiKey: e.target.value})}
      />
      {/* ... other fields ... */}
      <button type="submit" disabled={loading}>
        {loading ? 'Connecting...' : 'Connect X Account'}
      </button>
    </form>
  );
}
```

### Generate Content Component

```jsx
// components/GenerateContent.jsx
export default function GenerateContent() {
  const [topic, setTopic] = useState('');
  const [loading, setLoading] = useState(false);
  const userId = 'production_user'; // Get from auth/session

  const handleGenerate = async () => {
    setLoading(true);
    try {
      const response = await fetch('http://your-server:8000/generate-content', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ userId, topic })
      });
      
      const data = await response.json();
      if (data.success) {
        // Start polling for drafts or wait for webhook
        pollForDrafts(userId);
      }
    } catch (error) {
      alert('Error generating content');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <input
        value={topic}
        onChange={(e) => setTopic(e.target.value)}
        placeholder="Enter topic..."
      />
      <button onClick={handleGenerate} disabled={loading}>
        {loading ? 'Generating...' : 'Generate Content'}
      </button>
    </div>
  );
}
```

### Preview & Approve Component

```jsx
// components/PreviewDrafts.jsx
export default function PreviewDrafts() {
  const [drafts, setDrafts] = useState([]);
  const [selected, setSelected] = useState(0);
  const userId = 'production_user';
  const [posting, setPosting] = useState(false);

  useEffect(() => {
    // Poll for drafts or receive via webhook/WebSocket
    pollForDrafts(userId);
  }, []);

  const handleApprove = async () => {
    setPosting(true);
    try {
      const response = await fetch('http://your-server:8000/approve', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ userId, choice: selected })
      });
      
      const data = await response.json();
      if (data.success) {
        alert(`Tweet posted! View at: ${data.url}`);
      }
    } catch (error) {
      alert('Error posting tweet');
    } finally {
      setPosting(false);
    }
  };

  return (
    <div>
      <h2>Select Tweet Draft</h2>
      {drafts.map((draft, index) => (
        <div
          key={index}
          onClick={() => setSelected(index)}
          className={selected === index ? 'selected' : ''}
        >
          <p>{draft.content}</p>
          <p>Hashtags: {draft.hashtags.join(', ')}</p>
          {draft.mentions.length > 0 && (
            <p>Mentions: {draft.mentions.join(' ')}</p>
          )}
        </div>
      ))}
      <button onClick={handleApprove} disabled={posting}>
        {posting ? 'Posting...' : 'Post Selected Tweet'}
      </button>
    </div>
  );
}
```

## API Integration Service

```javascript
// services/api.js
const API_BASE_URL = 'http://your-server:8000';

export const api = {
  // Connect X account
  connectX: async (credentials) => {
    const response = await fetch(`${API_BASE_URL}/connect-x`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(credentials)
    });
    return response.json();
  },

  // Generate content
  generateContent: async (userId, topic) => {
    const response = await fetch(`${API_BASE_URL}/generate-content`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ userId, topic })
    });
    return response.json();
  },

  // Get drafts (polling)
  getDrafts: async (userId) => {
    // Note: Currently drafts are stored after /preview from Make.com
    // You might want to add a GET endpoint for drafts
    const response = await fetch(`${API_BASE_URL}/drafts/${userId}`);
    return response.json();
  },

  // Approve and post
  approve: async (userId, choice) => {
    const response = await fetch(`${API_BASE_URL}/approve`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ userId, choice })
    });
    return response.json();
  },

  // Get analytics
  getAnalytics: async (userId) => {
    const response = await fetch(`${API_BASE_URL}/analytics/${userId}`);
    return response.json();
  },

  // Get history
  getHistory: async (userId) => {
    const response = await fetch(`${API_BASE_URL}/history/${userId}`);
    return response.json();
  }
};
```

## Real-Time Updates (WebSocket Option)

For real-time draft notifications, add WebSocket support:

```python
# In main.py (server-side)
from fastapi import WebSocket

@app.websocket("/ws/{user_id}")
async def websocket_endpoint(websocket: WebSocket, user_id: str):
    await websocket.accept()
    # Send draft updates when available
    # Store websocket connections per user
```

```javascript
// Frontend WebSocket
const ws = new WebSocket('ws://your-server:8000/ws/production_user');

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  if (data.type === 'drafts_ready') {
    setDrafts(data.drafts);
  }
};
```

## Polling Alternative

If WebSockets aren't available, use polling:

```javascript
// Poll for drafts after generating content
const pollForDrafts = async (userId) => {
  const interval = setInterval(async () => {
    const drafts = await api.getDrafts(userId);
    if (drafts && drafts.length > 0) {
      setDrafts(drafts);
      clearInterval(interval);
    }
  }, 2000); // Poll every 2 seconds
  
  // Stop after 30 seconds
  setTimeout(() => clearInterval(interval), 30000);
};
```

## Complete Frontend Flow

```javascript
// App.jsx - Complete flow example
import { useState } from 'react';
import ConnectX from './components/ConnectX';
import GenerateContent from './components/GenerateContent';
import PreviewDrafts from './components/PreviewDrafts';
import Analytics from './components/Analytics';

export default function App() {
  const [step, setStep] = useState('connect'); // connect → generate → preview → analytics
  const [userId] = useState('production_user');

  return (
    <div className="app">
      {step === 'connect' && (
        <ConnectX onSuccess={() => setStep('generate')} />
      )}
      
      {step === 'generate' && (
        <GenerateContent
          userId={userId}
          onSuccess={() => setStep('preview')}
        />
      )}
      
      {step === 'preview' && (
        <PreviewDrafts
          userId={userId}
          onSuccess={() => setStep('analytics')}
        />
      )}
      
      {step === 'analytics' && (
        <Analytics userId={userId} />
      )}
    </div>
  );
}
```

## CORS Configuration

Make sure your `.env` has:

```env
CORS_ORIGINS=http://localhost:3000,https://your-replit-app.replit.dev
```

## Environment Variables (Frontend)

```javascript
// .env.local
REACT_APP_API_URL=http://localhost:8000
# or for production:
# REACT_APP_API_URL=https://your-mcp-server.com
```

## UI/UX Best Practices

1. **Loading States**
   - Show spinners during API calls
   - Disable buttons while processing

2. **Error Handling**
   - Display user-friendly error messages
   - Retry failed requests

3. **Success Feedback**
   - Show success messages
   - Link to posted tweets
   - Confirmations for destructive actions

4. **Responsive Design**
   - Mobile-friendly layout
   - Touch-friendly buttons

## Example Styling (CSS)

```css
.draft-card {
  border: 2px solid #e0e0e0;
  padding: 1rem;
  margin: 1rem 0;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.draft-card:hover {
  border-color: #1DA1F2; /* Twitter blue */
  transform: translateY(-2px);
}

.draft-card.selected {
  border-color: #1DA1F2;
  background-color: #E8F5FE;
}

.post-button {
  background: #1DA1F2;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
}

.post-button:disabled {
  background: #ccc;
  cursor: not-allowed;
}
```

## Next Steps

1. **Choose Framework**: React, Vue, or vanilla JS
2. **Set up Project**: Create frontend project
3. **Install Dependencies**: axios or fetch API
4. **Create Components**: Connect, Generate, Preview, Approve
5. **Style Interface**: Use CSS/Tailwind/Material-UI
6. **Test Integration**: Connect to your MCP server
7. **Deploy**: Deploy to Replit or your hosting

Your MCP server API is ready - just build the frontend! 🚀


