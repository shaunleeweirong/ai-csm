# AI CSM - LinkedIn Ads Assistant

A voice-powered AI assistant that helps LinkedIn advertisers navigate Campaign Manager. Share your screen, hold the button to talk, and get instant voice guidance.

## Features

- **Push-to-Talk**: Hold the button (or spacebar) to speak
- **Screen Vision**: AI sees your LinkedIn Campaign Manager screen
- **Voice Responses**: Natural voice guidance from Gemini AI
- **Barge-In**: Start talking to interrupt AI responses

## Quick Start

### 1. Get a Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Click "Get API Key" → "Create API key"
3. Copy the key

### 2. Run Locally

The app needs to run on HTTPS (or localhost) for microphone/screen access.

**Option A: Using Python**
```bash
cd ai-csm-linkedin
python3 -m http.server 8000
```
Open: http://localhost:8000

**Option B: Using Node.js**
```bash
npx serve .
```
Open: http://localhost:3000

**Option C: Using VS Code Live Server**
1. Install "Live Server" extension
2. Right-click `index.html` → "Open with Live Server"

### 3. Use the Assistant

1. Paste your Gemini API key
2. Click **Start Session**
3. Click **Share Screen** and select your LinkedIn Campaign Manager tab
4. Hold the **push-to-talk button** (or press and hold spacebar)
5. Ask your question, then release
6. Wait for the AI to respond

## Usage Tips

- **Be specific**: "What's the CTR for this campaign?" works better than "How's it doing?"
- **Wait for the screen**: Release the button after speaking; the AI captures your screen at that moment
- **Interrupt anytime**: Start talking to stop the AI mid-response
- **Share the right tab**: Make sure Campaign Manager is visible when you ask questions

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Connection error" | Check your API key is valid |
| No microphone | Grant browser permission, refresh |
| No screen share | Grant permission, try Chrome |
| No AI response | Check console for errors |
| Audio cuts out | Check speaker volume |

## Browser Support

| Browser | Support |
|---------|---------|
| Chrome | Full |
| Edge | Full |
| Firefox | Limited (screen capture issues) |
| Safari | Limited |

## Tech Stack

- Vanilla HTML/CSS/JavaScript
- Gemini 2.5 Flash Live API (WebSocket)
- Web Audio API
- MediaDevices API (getUserMedia, getDisplayMedia)

## Files

```
├── index.html          # Complete app
├── ARCHITECTURE.md     # Technical docs
├── README.md           # This file
└── CLAUDE.md           # Development guidelines
```

## API Costs

Uses Gemini 2.5 Flash which has generous free tier limits. Check [Google AI pricing](https://ai.google.dev/pricing) for current rates.

## Privacy

- API key is stored locally in your browser
- Audio/screen data is sent to Google's Gemini API
- No data is stored by this application

## License

MIT
