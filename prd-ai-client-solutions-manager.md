# PRD: AI Client Solutions Manager for LinkedIn Ads

## Introduction

The AI Client Solutions Manager is a voice-powered AI assistant that enables LinkedIn advertisers to get instant, expert-level support by simply sharing their screen and speaking their questions. The AI observes the user's Campaign Manager interface in real-time and responds conversationally via voice, providing guidance on campaign setup, optimization, troubleshooting, navigation, and analytics interpretation.

This solution aims to democratize access to CSM-level expertise, allowing all advertisers—from SMBs to enterprise—to self-serve effectively without waiting for human support, ultimately reducing dependency on human CSMs while improving advertiser satisfaction and campaign performance.

## Goals

- Enable advertisers to get instant voice-based answers to LinkedIn Ads questions by sharing their screen
- Reduce advertiser dependency on human CSMs for routine questions and guidance
- Provide 24/7 availability for advertiser support across all time zones
- Create a natural, conversational experience that feels like talking to a knowledgeable colleague
- Deliver a working prototype with full voice input → voice output conversational loop for hackathon demo

## User Stories

### US-001: Screen Share Initialization
**Description:** As an advertiser, I want to easily share my screen with the AI so that it can see what I'm looking at in Campaign Manager.

**Acceptance Criteria:**
- [ ] User can initiate screen share with a single click
- [ ] Browser prompts for screen/window selection
- [ ] Visual indicator confirms screen is being shared
- [ ] User can select specific window (Campaign Manager tab) or entire screen
- [ ] Graceful handling if user denies permission

### US-002: Microphone Access & Voice Input
**Description:** As an advertiser, I want to speak my questions naturally so that I don't have to type while navigating Campaign Manager.

**Acceptance Criteria:**
- [ ] User can enable microphone with a single click
- [ ] Visual indicator shows when mic is active/listening
- [ ] Push-to-talk OR continuous listening mode available
- [ ] Voice activity detection to know when user has finished speaking
- [ ] Real-time transcription displayed for user confirmation (optional)

### US-003: AI Screen Understanding
**Description:** As an advertiser, I want the AI to understand what's on my screen so that it can give contextually relevant answers.

**Acceptance Criteria:**
- [ ] AI receives screen frames at appropriate intervals (e.g., every 1-2 seconds or on-demand)
- [ ] AI correctly identifies Campaign Manager UI elements (campaigns, ad groups, ads, metrics)
- [ ] AI understands current page context (e.g., "you're on the campaign performance dashboard")
- [ ] AI can reference specific elements visible on screen in its response

### US-004: Voice Response Generation
**Description:** As an advertiser, I want the AI to respond with voice so that I can keep my eyes on the screen while receiving guidance.

**Acceptance Criteria:**
- [ ] AI generates natural-sounding voice responses using text-to-speech
- [ ] Response plays automatically after AI processes the question
- [ ] Voice is clear, professional, and easy to understand
- [ ] User can adjust volume or mute if needed
- [ ] Response length is appropriate (not too long-winded)

### US-005: Campaign Setup Guidance
**Description:** As an advertiser, I want help setting up campaigns so that I configure targeting, bidding, and creatives correctly.

**Acceptance Criteria:**
- [ ] AI can guide user through campaign objective selection
- [ ] AI provides targeting recommendations based on visible settings
- [ ] AI explains bidding strategies and recommends appropriate options
- [ ] AI reviews creative setup and offers improvement suggestions
- [ ] AI warns about common setup mistakes visible on screen

### US-006: Performance Troubleshooting
**Description:** As an advertiser, I want help understanding why my campaigns aren't performing so that I can take corrective action.

**Acceptance Criteria:**
- [ ] AI can analyze visible performance metrics (CTR, CPC, conversions, etc.)
- [ ] AI identifies potential issues (low delivery, high costs, poor engagement)
- [ ] AI provides specific, actionable recommendations
- [ ] AI explains the "why" behind performance issues in plain language

### US-007: Platform Navigation Assistance
**Description:** As an advertiser, I want help finding features in Campaign Manager so that I don't waste time searching.

**Acceptance Criteria:**
- [ ] AI can direct user to specific features ("Click on 'Account Assets' in the left menu")
- [ ] AI provides step-by-step navigation instructions
- [ ] AI recognizes when user is lost or on wrong page
- [ ] AI adapts instructions based on current screen location

### US-008: Reporting & Analytics Interpretation
**Description:** As an advertiser, I want help understanding my reports so that I can make data-driven decisions.

**Acceptance Criteria:**
- [ ] AI can read and interpret visible charts and metrics
- [ ] AI explains what metrics mean in business terms
- [ ] AI highlights notable trends or anomalies
- [ ] AI suggests actions based on data insights

### US-009: Conversation Continuity
**Description:** As an advertiser, I want to have a natural back-and-forth conversation so that I can ask follow-up questions.

**Acceptance Criteria:**
- [ ] AI maintains context from previous exchanges in the session
- [ ] User can ask follow-up questions without repeating context
- [ ] AI references previous answers when relevant
- [ ] Conversation history visible in UI (optional text log)

### US-010: Session Management
**Description:** As an advertiser, I want to easily start and end support sessions so that I'm in control of when the AI is active.

**Acceptance Criteria:**
- [ ] Clear "Start Session" button to begin screen share + mic
- [ ] Clear "End Session" button to stop all sharing
- [ ] Session ends gracefully with confirmation
- [ ] All streams (screen, mic) properly terminated on end

## Functional Requirements

- FR-1: The system must capture the user's screen using the browser's Screen Capture API (getDisplayMedia)
- FR-2: The system must capture the user's voice using the browser's MediaRecorder API or Web Audio API
- FR-3: The system must send screen frames to a multimodal AI model capable of vision understanding (e.g., GPT-4V, Claude with vision, Gemini)
- FR-4: The system must transcribe user speech to text using speech-to-text (e.g., Whisper API, Web Speech API, or Deepgram)
- FR-5: The system must combine screen context + user question into a prompt for the AI model
- FR-6: The system must convert AI text responses to speech using text-to-speech (e.g., ElevenLabs, OpenAI TTS, or browser SpeechSynthesis)
- FR-7: The system must play the voice response through the user's speakers/headphones
- FR-8: The system must maintain conversation history within a session for context continuity
- FR-9: The system must provide visual feedback for all states (listening, processing, speaking)
- FR-10: The system must handle errors gracefully (API failures, permission denials, network issues)
- FR-11: The AI must be prompted with LinkedIn Ads domain knowledge to provide accurate, expert-level responses

## Non-Goals (Out of Scope)

- No direct integration with LinkedIn Campaign Manager API (reads screen only, doesn't make changes)
- No automated actions on behalf of the user (AI advises, user executes)
- No persistent memory across sessions (each session starts fresh)
- No user authentication or account management
- No support for non-English languages (English only for MVP)
- No mobile support (desktop browser only)
- No recording or storage of user screen/voice data beyond the active session
- No integration with CRM or ticketing systems

## Design Considerations

### UI/UX Requirements
- Minimal, non-intrusive interface that doesn't obstruct Campaign Manager
- Floating widget or side panel design
- Clear visual states: Idle → Listening → Processing → Speaking
- Waveform or pulsing indicator when AI is speaking
- Mute/unmute and end session controls always accessible
- Dark mode support to match Campaign Manager aesthetic

### Suggested Layout
```
┌─────────────────────────────────────────────────────────┐
│  Campaign Manager (User's Screen)                       │
│                                                         │
│                                                         │
│                                           ┌───────────┐ │
│                                           │ AI Widget │ │
│                                           │           │ │
│                                           │ [Status]  │ │
│                                           │ 🎤 ⏹️     │ │
│                                           └───────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Voice UX Guidelines
- AI should introduce itself briefly on session start
- Responses should be concise (aim for 15-30 seconds max)
- AI should ask clarifying questions if query is ambiguous
- Natural conversational tone, not robotic or overly formal

## Technical Considerations

### Architecture Overview (Simplified with Gemini Live API)
```
┌──────────────────────────────────────────────────────────────┐
│                         BROWSER                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   Screen    │    │ Microphone  │    │    Speaker      │  │
│  │   Capture   │    │   Input     │    │    Output       │  │
│  └──────┬──────┘    └──────┬──────┘    └────────▲────────┘  │
│         │                  │                     │           │
│         └────────┬─────────┘                     │           │
│                  ▼                               │           │
│         ┌───────────────┐                        │           │
│         │   WebSocket   │────────────────────────┘           │
│         │   Connection  │                                    │
│         └───────┬───────┘                                    │
└─────────────────┼────────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              GEMINI LIVE API (All-in-One)                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  gemini-2.5-flash-native-audio-preview-12-2025       │   │
│  │                                                      │   │
│  │  • Native Audio Input (no separate STT needed)       │   │
│  │  • Vision/Screen Understanding (multimodal)          │   │
│  │  • Native Audio Output (no separate TTS needed)      │   │
│  │  • Voice Activity Detection (built-in)               │   │
│  │  • Barge-in Support (interrupt handling)             │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**Key Simplification:** Gemini Live API handles STT, LLM reasoning, vision understanding, and TTS in a single unified API call via WebSocket. No need for separate services!

### Key Technical Decisions

| Component | Implementation | Notes |
|-----------|---------------|-------|
| Screen Capture | `getDisplayMedia()` API | Browser native, captures at ~1fps |
| Audio Input | `getUserMedia()` API | 16-bit PCM, 16kHz, mono |
| Audio Output | Web Audio API | 24kHz sample rate from Gemini |
| AI Model | `gemini-2.5-flash-native-audio-latest` | Native audio + vision |
| Connection | WebSocket | Direct to Gemini Live API |
| Frontend | **Vanilla JS + HTML + CSS** | Single file, no build step |
| Backend | **None required** | Direct client-to-API |
| UI Framework | Plain CSS (clean, professional) | No dependencies |

**Why Vanilla JS (Path B)?**
- Fastest to build and iterate
- No build tools or npm required
- Easy to understand and modify
- Looks like a custom prototype (not Google's demo)
- Single HTML file = easy to deploy/share

### Gemini Live API Configuration
```javascript
// WebSocket endpoint
const API_KEY = 'your_api_key';
const WS_URL = `wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent?key=${API_KEY}`;

// Setup message (send first after connection)
const setupMessage = {
  setup: {
    model: "models/gemini-2.5-flash-native-audio-latest"
  }
};

// Audio input format
const audioChunk = {
  realtime_input: {
    media_chunks: [{
      data: "base64_encoded_pcm",
      mime_type: "audio/pcm"
    }]
  }
};

// Screen capture format
const screenFrame = {
  realtime_input: {
    media_chunks: [{
      data: "base64_encoded_jpeg",
      mime_type: "image/jpeg"
    }]
  }
};
```

**Verified from google-gemini/cookbook (Jan 2026)**

### Performance Requirements
- Voice input to voice response latency: < 3 seconds (Gemini Live is optimized for this)
- Screen frame capture: Send on-demand when user asks a question
- Barge-in: User can interrupt AI response at any time

### Dependencies
- Modern browser with getDisplayMedia support (Chrome, Edge recommended)
- Google AI API key (free tier available for testing)
- HTTPS required for screen/mic capture APIs (use localhost for dev)

### Privacy Considerations
- Screen and audio processed in real-time via Gemini API
- Use ephemeral tokens for production (not raw API keys in client)
- Clear user consent before capturing screen/mic
- Option to pause/stop sharing at any time
- Review Google's data usage policy for API tier (free tier may use data for training)

## Success Metrics

- **Demo Readiness:** Functional voice-to-voice conversation loop with screen context in hackathon demo
- **Response Relevance:** AI responses accurately address user's visible screen context (qualitative assessment)
- **Latency:** End-to-end response time under 8 seconds for 80% of interactions
- **Session Completion:** Users can complete a full Q&A session without errors or crashes
- **Wow Factor:** Demo elicits positive reactions from hackathon judges (clear value proposition)

## Open Questions

1. **Continuous Listening vs Push-to-Talk:** Gemini Live supports both. Continuous feels more natural but push-to-talk avoids accidental triggers. Which is better for demo?

2. **Screen Capture Frequency:** Should we stream video continuously (~1fps) or capture a single frame when user asks a question? Continuous uses more tokens but provides better context.

3. **System Prompt Optimization:** How detailed should the LinkedIn Ads knowledge be? Need to balance expertise with response speed.

4. **Ephemeral Tokens:** For hackathon demo, raw API key is fine. But should we implement ephemeral tokens for security best practice?

5. **Fallback Behavior:** If Gemini can't understand the screen or question, what's the graceful fallback?

6. **Demo Environment:** Should we use a sandbox/demo LinkedIn Campaign Manager account, or just show with any advertiser's screen?

---

## Tasks Checklist

### 🔧 Setup Tasks
- [ ] **T-001:** Get Google AI API key from [Google AI Studio](https://aistudio.google.com/apikey)
- [ ] **T-002:** Test Gemini Live API in browser at [AI Studio Live](https://aistudio.google.com/live)
- [ ] **T-003:** Create project folder structure (`/linkedin-ads-ai-assistant`)
- [ ] **T-004:** Create `ARCHITECTURE.md` documentation file
- [ ] **T-005:** Create `README.md` with setup instructions

### 🔌 Core Infrastructure Tasks
- [ ] **T-006:** Create `index.html` with basic HTML structure and CSS styling
- [ ] **T-007:** Implement WebSocket connection to Gemini Live API
- [ ] **T-008:** Add connection status handling (connected, disconnected, error)
- [ ] **T-009:** Implement error logging system with clear error messages

### 🎤 Audio Input Tasks
- [ ] **T-010:** Implement microphone access via `getUserMedia()` API
- [ ] **T-011:** Convert audio to 16-bit PCM, 16kHz, mono format
- [ ] **T-012:** Send audio chunks to Gemini via WebSocket
- [ ] **T-013:** Add microphone permission denied handling
- [ ] **T-014:** Add visual indicator for "listening" state

### 🖥️ Screen Capture Tasks
- [ ] **T-015:** Implement screen capture via `getDisplayMedia()` API
- [ ] **T-016:** Capture screen frames and encode as base64 JPEG
- [ ] **T-017:** Send screen frames to Gemini via WebSocket
- [ ] **T-018:** Add screen share permission denied handling
- [ ] **T-019:** Add visual indicator for "screen shared" state

### 🔊 Audio Output Tasks
- [ ] **T-020:** Receive audio response from Gemini API
- [ ] **T-021:** Decode PCM audio data (24kHz)
- [ ] **T-022:** Play audio through Web Audio API
- [ ] **T-023:** Add visual indicator for "AI speaking" state
- [ ] **T-024:** Implement barge-in (stop playback when user interrupts)

### 🎨 UI/UX Tasks
- [ ] **T-025:** Design clean, minimal UI layout
- [ ] **T-026:** Create "Start Session" button
- [ ] **T-027:** Create "Share Screen" button
- [ ] **T-028:** Create "End Session" button
- [ ] **T-029:** Implement status indicator (Idle → Listening → Processing → Speaking)
- [ ] **T-030:** Add conversation transcript display (optional)

### 🧠 AI Configuration Tasks
- [ ] **T-031:** Write LinkedIn Ads expert system prompt
- [ ] **T-032:** Configure Gemini model settings (responseModalities: AUDIO)
- [ ] **T-033:** Test AI responses with Campaign Manager screenshots
- [ ] **T-034:** Refine system prompt based on test results

### 🧪 Testing Tasks
- [ ] **T-035:** Test full loop: voice → screen → AI voice response
- [ ] **T-036:** Test error handling (permission denied, connection lost)
- [ ] **T-037:** Test on Chrome and Edge browsers
- [ ] **T-038:** Test with actual LinkedIn Campaign Manager screen

### 🎬 Demo Prep Tasks
- [ ] **T-039:** Create demo script with 3-5 specific scenarios
- [ ] **T-040:** Practice demo flow end-to-end
- [ ] **T-041:** Record backup video in case of live demo issues
- [ ] **T-042:** Prepare talking points for hackathon judges

---

## Implementation Phases (Hackathon Timeline)

### Phase 1: Setup & Proof of Concept (Day 1 Morning - 2-3 hours)
- [ ] Get Google AI API key from [Google AI Studio](https://aistudio.google.com/apikey)
- [ ] Test Gemini Live in browser at [AI Studio Live](https://aistudio.google.com/live)
- [ ] Clone starter template or set up basic HTML/JS project
- [ ] Implement basic WebSocket connection to Gemini Live API
- [ ] Test: Can send audio, get audio response back?

### Phase 2: Screen Capture Integration (Day 1 Afternoon - 3-4 hours)
- [ ] Implement `getDisplayMedia()` for screen capture
- [ ] Capture screen frames and encode as base64
- [ ] Send screen frames alongside audio to Gemini
- [ ] Test: Does Gemini understand what's on screen?
- [ ] Add LinkedIn Ads system prompt for domain expertise

### Phase 3: Audio Playback & UX (Day 1 Evening - 2-3 hours)
- [ ] Implement audio playback from Gemini responses
- [ ] Handle voice activity detection (when user stops speaking)
- [ ] Implement barge-in (stop playback when user interrupts)
- [ ] Add visual indicators (listening, processing, speaking)
- [ ] Test full loop: speak → see screen → hear response

### Phase 4: Polish & Demo Prep (Day 2 - 4-6 hours)
- [ ] Refine UI/UX - clean, minimal design
- [ ] Improve system prompt with LinkedIn Ads examples
- [ ] Add session start/stop controls
- [ ] Handle edge cases (permission denied, connection lost)
- [ ] Create demo script with specific LinkedIn Ads scenarios
- [ ] Practice demo flow
- [ ] Record backup video in case of live demo issues

### Stretch Goals (If Time Permits)
- [ ] Add conversation history display (text transcript)
- [ ] Implement push-to-talk as alternative to continuous listening
- [ ] Add "What do you see?" button for on-demand screen analysis
- [ ] Custom voice selection (if Gemini supports it)

---

## Development Guidelines (claude.md)

### Core Principles
1. **Think first, then act.** Read the codebase for relevant files before making changes.
2. **Check in before major changes.** Verify the plan with the developer before implementing.
3. **Explain at a high level.** Every step, provide a brief summary of what changed.
4. **Simplicity above all.** Make every task and code change as simple as possible. Avoid massive or complex changes. Every change should impact as little code as possible.
5. **Maintain documentation.** Keep an `ARCHITECTURE.md` file that describes how the app works inside and out.
6. **No speculation.** Never make claims about code without reading it first. If a file is referenced, read it before answering. Give grounded, hallucination-free answers.

### Technical Standards
- **UI/UX:** Clean, professional styling with vanilla CSS
- **Error Logging:** Include comprehensive error logging with clear feedback on error location and description
- **Console Logging:** Log key events for debugging (connection status, audio state, errors)

### MCP Response Handling
Any MCP response over 50 lines must be saved to `.context/mcp/`:
```bash
# After large MCP call, save response
echo '{response}' > .context/mcp/{server}/{tool}_$(date +%s).json

# Report summary only, e.g.:
# "Saved 200 lines to .context/mcp/gemini/live_api_1704729600.json"
```

### File Structure (Target)
```
/linkedin-ads-ai-assistant
├── index.html          # Main app (single file for MVP)
├── ARCHITECTURE.md     # How the app works
├── README.md           # Setup instructions
├── .env.example        # API key template
└── .context/
    └── mcp/            # Saved MCP responses
```

---

*PRD Version: 1.1*  
*Created: January 2026*  
*Updated: January 2026 — Switched to Path B (vanilla JS), added dev guidelines*  
*Author: Shaun (Lead CSM @ LinkedIn)*  
*Hackathon Project*
