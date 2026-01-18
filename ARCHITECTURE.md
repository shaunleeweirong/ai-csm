# Architecture: AI CSM LinkedIn Assistant

## Overview

A voice-powered AI assistant that helps LinkedIn advertisers navigate Campaign Manager. Users share their screen and use push-to-talk to ask questions; the AI sees the screen and responds with voice guidance.

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Browser (index.html)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │  Microphone  │    │   Screen     │    │   Speaker    │      │
│  │  (getUserMedia) │ │ (getDisplayMedia)│ │ (Web Audio) │      │
│  └──────┬───────┘    └──────┬───────┘    └──────▲───────┘      │
│         │                   │                   │               │
│         ▼                   ▼                   │               │
│  ┌──────────────┐    ┌──────────────┐          │               │
│  │ PCM Encoder  │    │ JPEG Capture │          │               │
│  │ (16-bit,16kHz)│   │ (on-demand)  │          │               │
│  └──────┬───────┘    └──────┬───────┘          │               │
│         │                   │                   │               │
│         └───────┬───────────┘                   │               │
│                 ▼                               │               │
│         ┌──────────────┐               ┌───────┴──────┐        │
│         │  WebSocket   │◄─────────────►│ PCM Decoder  │        │
│         │   Client     │               │(24kHz output)│        │
│         └──────┬───────┘               └──────────────┘        │
│                │                                                │
└────────────────┼────────────────────────────────────────────────┘
                 │
                 ▼ WSS
┌────────────────────────────────────────────────────────────────┐
│              Gemini 2.5 Flash Live API                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐               │
│  │ Speech-to- │  │   Vision   │  │ Text-to-   │               │
│  │   Text     │  │ (Screen)   │  │  Speech    │               │
│  └────────────┘  └────────────┘  └────────────┘               │
└────────────────────────────────────────────────────────────────┘
```

## Data Flow

### 1. User Speaks (Push-to-Talk)
```
User holds button → getUserMedia() → AudioContext → ScriptProcessor
→ Float32 → Int16 PCM (16kHz) → Base64 → WebSocket → Gemini
```

### 2. Screen Capture (On-Demand)
```
User releases button → ImageCapture.grabFrame() → Canvas
→ JPEG (70% quality) → Base64 → WebSocket → Gemini
```

### 3. AI Responds
```
Gemini → WebSocket → Base64 PCM (24kHz) → ArrayBuffer
→ Int16 → Float32 → AudioBuffer → AudioBufferSource → Speaker
```

## Key Components

### State Management
```javascript
const state = {
    ws: null,              // WebSocket connection
    isConnected: false,    // Connection status
    isListening: false,    // Push-to-talk active
    isSpeaking: false,     // AI is outputting audio
    mediaStream: null,     // Microphone stream
    screenStream: null,    // Screen capture stream
    audioContext: null,    // Web Audio context
    audioQueue: [],        // Pending audio chunks
    isPlaying: false       // Audio playback in progress
}
```

### WebSocket Messages

**Setup Message (sent on connect):**
```json
{
    "setup": {
        "model": "models/gemini-2.5-flash-preview-native-audio-dialog",
        "generationConfig": {
            "responseModalities": ["AUDIO"],
            "speechConfig": {
                "voiceConfig": {
                    "prebuiltVoiceConfig": { "voiceName": "Puck" }
                }
            }
        },
        "systemInstruction": {
            "parts": [{ "text": "..." }]
        }
    }
}
```

**Audio Input (while holding button):**
```json
{
    "realtimeInput": {
        "mediaChunks": [{
            "mimeType": "audio/pcm;rate=16000",
            "data": "<base64>"
        }]
    }
}
```

**Screen Capture (on button release):**
```json
{
    "realtimeInput": {
        "mediaChunks": [{
            "mimeType": "image/jpeg",
            "data": "<base64>"
        }]
    }
}
```

**End of Turn:**
```json
{
    "clientContent": {
        "turnComplete": true
    }
}
```

**Server Response:**
```json
{
    "serverContent": {
        "modelTurn": {
            "parts": [{
                "inlineData": {
                    "mimeType": "audio/pcm;rate=24000",
                    "data": "<base64>"
                }
            }]
        }
    }
}
```

## Audio Format Details

| Direction | Sample Rate | Bit Depth | Channels | Format |
|-----------|-------------|-----------|----------|--------|
| Input     | 16000 Hz    | 16-bit    | Mono     | PCM    |
| Output    | 24000 Hz    | 16-bit    | Mono     | PCM    |

### PCM Conversion

**Float32 → Int16 (for input):**
```javascript
for (let i = 0; i < inputData.length; i++) {
    const s = Math.max(-1, Math.min(1, inputData[i]));
    int16Data[i] = s < 0 ? s * 0x8000 : s * 0x7FFF;
}
```

**Int16 → Float32 (for output):**
```javascript
for (let i = 0; i < int16Array.length; i++) {
    float32Array[i] = int16Array[i] / 32768;
}
```

## UI States

| State | Status Dot | Description |
|-------|------------|-------------|
| Disconnected | Gray | No active session |
| Connecting | Yellow (pulse) | WebSocket connecting |
| Connected | Green | Ready for interaction |
| Listening | Blue (fast pulse) | Recording user speech |
| Processing | Purple (pulse) | Waiting for AI response |
| Speaking | Red (pulse) | AI audio playing |
| Error | Red | Error occurred |

## Barge-In Handling

When user starts talking while AI is speaking:
1. Clear `audioQueue`
2. Close `AudioContext`
3. Set `isSpeaking = false`
4. Start recording user audio

## Error Handling

| Error | User Message | Recovery |
|-------|--------------|----------|
| Invalid API key | "Check your API key" | Re-enter key |
| WebSocket disconnect | "Connection lost. Please reconnect." | Click Start |
| Microphone denied | "Microphone access denied" | Grant permission |
| Screen share denied | "Screen sharing denied or failed" | Try again |

## Security Considerations

- API key stored in localStorage (user's browser only)
- All communication over WSS (TLS encrypted)
- Screen capture requires explicit user permission
- Microphone requires explicit user permission

## Browser Compatibility

- Chrome 74+ (required for ImageCapture API)
- Edge 79+
- Firefox (limited - ImageCapture may need polyfill)
- Safari (limited - getDisplayMedia support varies)

## File Structure

```
/ai-csm-linkedin
├── index.html          # Complete app (HTML + CSS + JS)
├── ARCHITECTURE.md     # This file
├── README.md           # Setup instructions
└── CLAUDE.md           # Development guidelines
```
