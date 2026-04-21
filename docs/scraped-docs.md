# SLNG — Scraped Documentation

**Source:** https://slng.ai
**Pages scraped:** 15
**Total characters:** 78084

---

## 

**URL:** https://docs.slng.ai/getting-started.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Getting Started
> Get up and running with the SLNG API in minutes.
export const AudioPlayer = ({src, title = "Audio", description, autoPlay = false, loop = false, variant = "default"}) => {
const audioId = useId();
const isCompact = variant === "compact";
const audioRef = useRef(null);
const [isPlaying, setIsPlaying] = useState(false);
const togglePlayback = () => {
const audio = audioRef.current;
if (!audio) return;
if (audio.paused) {
void audio.play();
setIsPlaying(true);
return;
}
audio.pause();
setIsPlaying(false);
};
return
{!isCompact &&
{title}
{description &&
{description}
}
Download
}
{isCompact ? <>
{isPlaying ? "❚❚" : "▶"}
setIsPlaying(false)}>
Your browser does not support the audio element.
:
Your browser does not support the audio element.
}
;
};
In about five minutes, you will generate an audio file from text and transcribe an audio recording.
## Prerequisites
* An SLNG API account
* An API key (get one at [app.slng.ai](https://app.slng.ai/api-keys))
* Basic knowledge of REST APIs or WebSockets
## Authentication
All API requests require authentication using an API key in the `Authorization` header:
```bash theme={null}
Authorization: Bearer YOUR_API_KEY
```
Replace `YOUR_API_KEY` with the actual API key you got from the Dashboard.
## Your First Request
Let's start by making a simple Text-to-Speech (TTS) request using the HTTP API.
You can turn any text into an audio file, like this:
```bash theme={null}
curl https://api.slng.ai/v1/tts/slng/deepgram/aura:2 \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"text": "Hello from sunny Barcelona!"
}' \
--output hello.wav
```
Replace `YOUR_API_KEY` with your actual API key and run this command in your terminal.
After a few seconds when the request completes, you should have a `hello.wav` audio file in the current directory.
It will sound like this:
Now we want to transcribe an audio file. It turns the audio into a text we can manipulate and analyze later.
First, you need to download this sample audio file on your machine.
And then run the following code snippet in your terminal:
```bash theme={null}
curl https://api.slng.ai/v1/stt/slng/deepgram/nova:3 \
-H "Authorization: Bearer YOUR_API_KEY" \
-F "audio=@micro-machines.wav" \
-F "language=en"
```
And after a few seconds you should get the following response:
```json theme={null}
{
"text": "is the micro machine man presenting the most midget miniature motorcade of micro machine...",
"transcript": "is the micro machine man presenting the most midget miniature motorcade of micro machine...",
"confidence": 0.9749991,
"duration": 29.888374,
"language": "en",
"metadata": {
"request_id": "f5778fa4-40f9-4d60-993b-2f43f0164221",
"model": "nova-3",
"duration": 29.888374,
"channels": 1
}
}
```
This works with local files but it also works with remote files by providing a URL instead of uploading the audio data directly.
Here is how you would do that:
```bash theme={null}
curl https://api.slng.ai/v1/stt/slng/deepgram/nova:3-multi \
-H "Authorization: Bearer YOUR_API_KEY" \
-H 'Content-Type: application/json' \
--data '{"url":"https://docs.slng.ai/audio/micro-machines.wav", "language":"en"}'
```
And it should give you the same response as the previous example.
## Go Further
Now that you've made your first API calls, you can explore more advanced features and examples.
Test text-to-speech in the browser without writing code.
Combine streaming STT, low-latency TTS, and tool-calling to greet, route, and escalate calls.
Copy-paste ready examples in cURL, JavaScript, and Python for text-to-speech.
Transcribe audio files and streams with examples in multiple languages.
Explore all available TTS and STT models and find the right one for your use case.
Understand when to use each protocol and their trade-offs.
Create API keys, configure telephony, and manage agents from the dashboard.

---

## 

**URL:** https://docs.slng.ai/integrations/overview.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Integrations
> Connect SLNG to your existing voice infrastructure with third-party integrations.
Use SLNG's STT and TTS models through third-party voice platforms. Each integration translates the platform's native protocol into SLNG API calls.
## Available integrations
Use SLNG models inside LiveKit Agents with the livekit-plugins-slng adapter.
Connect Cognigy voice bots to SLNG STT and TTS models.
Route Jambonz calls through SLNG for speech processing.

---

## 

**URL:** https://docs.slng.ai/unified-api/overview.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# SLNG Unified API
> One endpoint pattern for every STT and TTS model. Swap providers by changing the URL.
One endpoint pattern for every STT and TTS model on the platform. Switch providers by changing the URL path. Your code, auth, and request format don't change.
## Swap models by changing the URL
Every request uses the same base URL. The only part that changes is the model path:
|                  | Base URL                             | Model path                         |
| ---------------- | ------------------------------------ | ---------------------------------- |
| Deepgram Nova 3  | `api.slng.ai/v1/bridges/unmute/stt/` | **`deepgram/nova:3`**              |
| Whisper Large v3 | `api.slng.ai/v1/bridges/unmute/stt/` | **`slng/openai/whisper:large-v3`** |
| Deepgram Aura 2  | `api.slng.ai/v1/bridges/unmute/tts/` | **`slng/deepgram/aura:2`**         |
| Orpheus English  | `api.slng.ai/v1/bridges/unmute/tts/` | **`slng/canopylabs/orpheus:en`**   |
Authentication, request body, and response format are identical. Only the path differs.
## Works over HTTP and WebSocket
The same model path works with both protocols:
| Protocol  | URL                                                              |
| --------- | ---------------------------------------------------------------- |
| HTTP      | `https://api.slng.ai/v1/bridges/unmute/tts/slng/deepgram/aura:2` |
| WebSocket | `wss://api.slng.ai/v1/bridges/unmute/tts/slng/deepgram/aura:2`   |
Use HTTP for batch jobs and file conversion. Use WebSocket for real-time streaming and voice agents. See [HTTP vs. WebSocket](/protocols) for details.
## Get started
### Prerequisites
* An SLNG API key ([get one here](https://app.slng.ai/api-keys))
* `curl` installed (or any HTTP client)
### Authentication
All requests require a Bearer token:
```bash theme={null}
Authorization: Bearer YOUR_API_KEY
```
### Text-to-Speech
Generate speech from text. Here's a request using Orpheus English:
```bash theme={null}
curl -X POST https://api.slng.ai/v1/bridges/unmute/tts/slng/canopylabs/orpheus:en \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"model": "slng/canopylabs/orpheus:en",
"voice": "tara",
"text": "Hello from the SLNG Unified API!"
}' \
--output hello.wav
```
This saves a WAV file. You can set encoding and sample rate through the `config` object.
Switch to Deepgram Aura 2, just change it in the URL, pass it as a parameter and adapt the voice.
```bash highlight={1,5-6} theme={null}
curl -X POST https://api.slng.ai/v1/bridges/unmute/tts/slng/deepgram/aura:2-en \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"model": "slng/deepgram/aura:2-en",
"voice": "asteria-en",
"text": "Hello from the SLNG Unified API!"
}' \
--output hello.wav
```
### Speech-to-Text
Transcribe audio with Deepgram Nova 3:
```bash theme={null}
curl -X POST https://api.slng.ai/v1/bridges/unmute/stt/slng/deepgram/nova:3-multi \
-H "Authorization: Bearer YOUR_API_KEY" \
-F "audio=@recording.wav" \
-F "language=en"
```
Switch to Whisper for multilingual transcription — only the URL changes. Whisper auto-detects the language, so the `language` parameter is optional:
```bash highlight={1} theme={null}
curl -X POST https://api.slng.ai/v1/bridges/unmute/stt/slng/openai/whisper:large-v3 \
-H "Authorization: Bearer YOUR_API_KEY" \
-F "audio=@recording.wav"
```
### WebSocket streaming
The same model paths work over WebSocket for real-time streaming. Connect to `wss://` instead of posting to `https://`.
The browser WebSocket API does not support custom headers. Pass the API key as a query parameter or use a server-side WebSocket client. The example below uses the Node.js `ws` library.
```javascript theme={null}
import WebSocket from "ws";
const ws = new WebSocket(
"wss://api.slng.ai/v1/bridges/unmute/tts/slng/deepgram/aura:2-en",
{ headers: { Authorization: "Bearer YOUR_API_KEY" } }
);
ws.on("open", () => {
ws.send(JSON.stringify({
model: "slng/deepgram/aura:2-en",
voice: "asteria-en",
text: "Streaming audio in real time."
}));
});
ws.on("message", (data) => {
// Binary frames contain audio chunks
if (Buffer.isBuffer(data)) {
process.stdout.write(data);
}
});
```
For browser-based WebSocket examples, see [TTS over WebSocket](/examples/tts-websocket).
## Next steps
Why a unified interface matters for voice AI.
See which parameters each provider supports.
Browse all models available through the Unified API.
When to use each protocol and their trade-offs.

---

## 

**URL:** https://docs.slng.ai/agents/embed-web.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Embed a voice agent on your site
> Add a browser-based voice session with an SLNG agent to any web page using LiveKit and a lightweight backend proxy.
You can let visitors talk to an SLNG voice agent directly in the browser. You need a small backend to create the web session (keeps your API key off the client) and a frontend that connects to LiveKit for real-time audio.
## Prerequisites
* A configured [Voice Agent](/voice-agents) with its agent ID
* An SLNG API key (get one at [app.slng.ai](https://app.slng.ai/api-keys))
* A backend you can deploy server-side code to (Node.js, Deno, Python, etc.)
* A frontend project with React (the examples below use React, but the LiveKit client SDK works with any framework)
## How it works
```mermaid theme={null}
sequenceDiagram
participant Browser
participant Backend as Your backend
participant SLNG as SLNG API
participant LK as LiveKit room
Browser->>Backend: POST /api/session
Backend->>SLNG: POST /v1/agents/{id}/web-sessions
SLNG-->>Backend: livekit_url + livekit_token
Backend-->>Browser: livekit_url + livekit_token
Browser->>LK: Connect (token)
Browser->>LK: Publish mic audio
LK-->>Browser: Agent audio + transcripts
```
1. The browser asks your backend to start a session.
2. Your backend calls the SLNG web-sessions endpoint and forwards the LiveKit credentials back.
3. The browser connects to the LiveKit room, publishes the mic, and plays the agent's audio.
## Step 1: Create a backend endpoint
Your backend proxies the SLNG API so the API key never reaches the browser.
Never call the SLNG API directly from client-side code. Your `SLNG_API_KEY`
must stay server-side.
The only call you need is:
```
POST https://api.slng.ai/v1/agents/{agent_id}/web-sessions
```
```javascript Node.js (Express) theme={null}
import express from "express";
const app = express();
app.use(express.json());
const SLNG_API_KEY = process.env.SLNG_API_KEY;
const SLNG_AGENT_ID = process.env.SLNG_AGENT_ID;
app.post("/api/session", async (req, res) => {
const response = await fetch(
`https://api.slng.ai/v1/agents/${SLNG_AGENT_ID}/web-sessions`,
{
method: "POST",
headers: {
"Content-Type": "application/json",
Authorization: `Bearer ${SLNG_API_KEY}`,
},
body: JSON.stringify({
arguments: {},
...(req.body.participant_name
? { participant_name: req.body.participant_name }
: {}),
}),
}
);
const data = await response.json();
if (!response.ok) {
return res.status(response.status).json({ error: "SLNG API error", details: data });
}
res.json(data);
});
app.listen(3001);
```
```python Python (FastAPI) theme={null}
import os
import httpx
from fastapi import FastAPI
from pydantic import BaseModel
app = FastAPI()
SLNG_API_KEY = os.environ["SLNG_API_KEY"]
SLNG_AGENT_ID = os.environ["SLNG_AGENT_ID"]
class SessionRequest(BaseModel):
participant_name: str | None = None
@app.post("/api/session")
async def create_session(body: SessionRequest):
async with httpx.AsyncClient() as client:
payload = {"arguments": {}}
if body.participant_name:
payload["participant_name"] = body.participant_name
r = await client.post(
f"https://api.slng.ai/v1/agents/{SLNG_AGENT_ID}/web-sessions",
headers={
"Content-Type": "application/json",
"Authorization": f"Bearer {SLNG_API_KEY}",
},
json=payload,
)
return r.json()
```
The response includes the fields you need for the frontend:
```json theme={null}
{
"livekit_url": "wss://...",
"livekit_token": "...",
"call_id": "...",
"max_session_seconds": 300
}
```
## Step 2: Install the LiveKit client SDK
```bash theme={null}
npm install livekit-client
```
## Step 3: Connect to the LiveKit room
Call your backend to get a session, then connect to the room:
```tsx theme={null}
import { Room, RoomEvent, createLocalAudioTrack } from "livekit-client";
async function startSession() {
// 1. Get session credentials from your backend
const res = await fetch("/api/session", {
method: "POST",
headers: { "Content-Type": "application/json" },
body: JSON.stringify({ participant_name: "visitor" }),
});
const session = await res.json();
// 2. Create and connect to the LiveKit room
const room = new Room({ adaptiveStream: true, dynacast: true });
await room.connect(session.livekit_url, session.livekit_token);
// 3. Publish your microphone
const micTrack = await createLocalAudioTrack();
await room.localParticipant.publishTrack(micTrack);
return { room, micTrack, session };
}
```
The browser will prompt the user for microphone access on `createLocalAudioTrack()`.
If your page is not served over HTTPS, most browsers will block the request.
## Step 4: Play the agent's audio
Attach the agent's remote audio track to the DOM so the browser plays it:
```tsx theme={null}
room.on(RoomEvent.TrackSubscribed, (track) => {
if (track.kind !== "audio") return;
const el = track.attach();
el.autoplay = true;
document.body.appendChild(el);
});
room.on(RoomEvent.TrackUnsubscribed, (track) => {
track.detach().forEach((el) => el.remove());
});
```
## Step 5: Show live transcripts
Transcript updates arrive over a LiveKit data channel on the `slng.transcript.v1` topic:
```tsx theme={null}
const TRANSCRIPT_TOPIC = "slng.transcript.v1";
room.on(RoomEvent.DataReceived, (payload, _participant, _kind, topic) => {
if (topic !== TRANSCRIPT_TOPIC) return;
const msg = JSON.parse(new TextDecoder().decode(payload));
if (msg.type === "conversation_item_added" && msg.item) {
const { id, role, content, created_at } = msg.item;
const text = Array.isArray(content) ? content.join("\n") : String(content);
// Append { id, role, content: text, created_at } to your transcript state
}
});
```
Each transcript item has:
| Field        | Description                                       |
| ------------ | ------------------------------------------------- |
| `id`         | Unique message ID (use to deduplicate)            |
| `role`       | `"user"` or `"assistant"`                         |
| `content`    | The transcribed text (string or array of strings) |
| `created_at` | Timestamp                                         |
## Step 6: Add mute and disconnect controls
```tsx theme={null}
// Toggle mute
async function toggleMute(micTrack, muted) {
if (muted) {
await micTrack.unmute();
} else {
await micTrack.mute();
}
return !muted;
}
// End the session
async function disconnect(room, micTrack) {
micTrack.stop();
await room.disconnect();
}
```
## Step 7: Detect who is speaking
The active-speakers event tells you when the agent is talking, so you can drive a visual indicator or avatar animation:
```tsx theme={null}
room.on(RoomEvent.ActiveSpeakersChanged, (speakers) => {
const agentIsSpeaking = speakers.some(
(p) => p.identity !== room.localParticipant.identity
);
// Update your UI based on agentIsSpeaking
});
```
## Optional: Add a visual persona
A voice-only interface gives users no visual cue about what the agent is doing. Adding an animated persona — an orb, waveform, or avatar — makes the experience feel more responsive. Two ready-made libraries work well here:
A React component with built-in states: `idle`, `listening`, `speaking`, `thinking`. Drop it in and map LiveKit events to states.
Orb and avatar components designed for voice interfaces, with audio-reactive animations.
To wire either library up, map your session and LiveKit events to persona states:
```tsx theme={null}
// Derive a persona state from your session + LiveKit events
function getPersonaState({ status, muted, agentIsSpeaking }) {
if (status === "connecting") return "idle";
if (status === "ended") return "idle";
if (agentIsSpeaking) return "speaking";
if (muted) return "thinking";
return "listening";
}
// Update on active-speaker changes (Step 7)
room.on(RoomEvent.ActiveSpeakersChanged, (speakers) => {
const agentIsSpeaking = speakers.some(
(p) => p.identity !== room.localParticipant.identity
);
setPersonaState(getPersonaState({ status, muted, agentIsSpeaking }));
});
```
## Putting it all together
A minimal React component with all the steps above wired together:
```tsx theme={null}
import { useEffect, useRef, useState, useCallback } from "react";
import {
Room,
RoomEvent,
createLocalAudioTrack,
type LocalAudioTrack,
type RemoteTrack,
} from "livekit-client";
const TRANSCRIPT_TOPIC = "slng.transcript.v1";
interface SessionData {
livekit_url: string;
livekit_token: string;
call_id: string;
max_session_seconds: number;
}
interface TranscriptItem {
id: string;
role: "user" | "assistant";
content: string;
}
export default function VoiceSession() {
const [status, setStatus] = useState<"idle" | "connecting" | "active" | "ended">("idle");
const [muted, setMuted] = useState(false);
const [transcript, setTranscript] = useState
([]);
const roomRef = useRef
(null);
const micRef = useRef
(null);
const start = useCallback(async () => {
setStatus("connecting");
// Get session from your backend
const res = await fetch("/api/session", {
method: "POST",
headers: { "Content-Type": "application/json" },
body: JSON.stringify({}),
});
const session: SessionData = await res.json();
const room = new Room({ adaptiveStream: true, dynacast: true });
roomRef.current = room;
// Play agent audio
room.on(RoomEvent.TrackSubscribed, (track: RemoteTrack) => {
if (track.kind !== "audio") return;
const el = track.attach() as HTMLAudioElement;
el.autoplay = true;
document.body.appendChild(el);
});
room.on(RoomEvent.TrackUnsubscribed, (track: RemoteTrack) => {
track.detach().forEach((el) => el.remove());
});
// Transcript
room.on(
RoomEvent.DataReceived,
(payload: Uint8Array, _p: unknown, _k: unknown, topic?: string) => {
if (topic !== TRANSCRIPT_TOPIC) return;
try {
const msg = JSON.parse(new TextDecoder().decode(payload));
if (msg.type === "conversation_item_added" && msg.item) {
const { id, role, content } = msg.item;
const text = Array.isArray(content) ? content.join("\n") : String(content);
setTranscript((prev) =>
prev.find((t) => t.id === id) ? prev : [...prev, { id, role, content: text }]
);
}
} catch {
// ignore malformed messages
}
}
);
room.on(RoomEvent.Disconnected, () => setStatus("ended"));
await room.connect(session.livekit_url, session.livekit_token);
const micTrack = await createLocalAudioTrack();
micRef.current = micTrack;
await room.localParticipant.publishTrack(micTrack);
setStatus("active");
}, []);
const toggleMute = async () => {
if (!micRef.current) return;
muted ? await micRef.current.unmute() : await micRef.current.mute();
setMuted((m) => !m);
};
const disconnect = useCallback(async () => {
micRef.current?.stop();
micRef.current = null;
await roomRef.current?.disconnect();
roomRef.current = null;
setStatus("ended");
}, []);
// Cleanup on unmount
useEffect(() => {
return () => {
micRef.current?.stop();
roomRef.current?.disconnect();
};
}, []);
return (
{status === "idle" &&
Start conversation
}
{status === "connecting" &&
Connecting…
}
{status === "active" && (
{muted ? "Unmute" : "Mute"}
End call
)}
{status === "ended" &&
Session ended.
}
{transcript.map((item) => (
{item.role}:
{item.content}
))}
);
}
```
## Next steps
* Set up your agent with custom prompts and tools in the [Dashboard](/dashboard/agent-infra)
* See the [Voice Agents API](/voice-agents) for agent configuration options
* Add phone call support with [Telephony](/dashboard/telephony)
* Add a visual persona with [Vercel AI SDK](https://elements.ai-sdk.dev/components/persona) or [ElevenLabs UI](https://ui.elevenlabs.io/docs/components)

---

## 

**URL:** https://docs.slng.ai/agents/livekit-plugin.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# LiveKit Plugin
> Connect LiveKit Agents to any STT and TTS model through the SLNG gateway.
`livekit-plugins-slng` adds STT and TTS adapters for [LiveKit Agents](https://docs.livekit.io/agents/). It lets you use any model on the SLNG gateway from within a LiveKit agent.
## Prerequisites
* Python 3.9+
* A [LiveKit Agents](https://docs.livekit.io/agents/) project
* An SLNG API key (get one at [app.slng.ai](https://app.slng.ai/api-keys))
## Installation
```bash theme={null}
pip install livekit-plugins-slng
```
## Credentials
You need an SLNG API key. The plugin reads it from the `SLNG_API_KEY` environment variable automatically:
```bash theme={null}
export SLNG_API_KEY="your-slng-api-key"
```
You can also pass it explicitly via `api_key`:
```python theme={null}
stt = slng.STT(api_key="your-slng-api-key", model="deepgram/nova:3")
```
## Quickstart
Create an STT and TTS instance, then pass them to your LiveKit agent session:
```python theme={null}
from livekit.plugins import slng
stt = slng.STT(
api_key="your-slng-api-key",
model="deepgram/nova:3",
region_override="eu-west-1",
language="en",
)
tts = slng.TTS(
api_key="your-slng-api-key",
model="deepgram/aura:2",
region_override=["eu-west-1", "us-east-1"],
voice="aura-2-thalia-en",
language="en",
)
```
## Region override
The plugin supports gateway region routing through the `region_override` option on both `STT` and `TTS`.
This maps directly to the gateway's `X-Region-Override` header.
You can pass either a single region:
```python theme={null}
stt = slng.STT(
api_key="your-slng-api-key",
model="deepgram/nova:3",
region_override="eu-west-1",
)
```
Or multiple preferred regions in priority order:
```python theme={null}
tts = slng.TTS(
api_key="your-slng-api-key",
model="deepgram/aura:2",
voice="aura-2-thalia-en",
region_override=["eu-west-1", "us-east-1"],
)
```
See the full region list and override behavior at [docs.slng.ai/region-override](https://docs.slng.ai/region-override).
## Full voice agent example
This example wires up STT, TTS, and VAD into a complete LiveKit agent that greets the user on join:
```python theme={null}
from livekit.agents import Agent, AgentSession, JobContext, WorkerOptions, cli
from livekit.plugins import silero, slng
SLNG_API_KEY = "your-slng-api-key"
class MyAgent(Agent):
async def on_enter(self):
await self.session.say("Hello! How can I help?")
async def entrypoint(ctx: JobContext):
await ctx.connect()
stt = slng.STT(
api_key=SLNG_API_KEY,
model="deepgram/nova:3",
language="en",
sample_rate=16000,
enable_partial_transcripts=True,
)
tts = slng.TTS(
api_key=SLNG_API_KEY,
model="deepgram/aura:2",
voice="aura-2-thalia-en",
language="en",
sample_rate=24000,
)
session = AgentSession(
stt=stt,
tts=tts,
vad=silero.VAD.load(),
turn_detection="vad",
allow_interruptions=True,
)
await session.start(agent=MyAgent(), room=ctx.room)
if __name__ == "__main__":
cli.run_app(WorkerOptions(entrypoint_fnc=entrypoint))
```
## Model identifiers
Models follow the format `provider/model:variant`. Prefix with `slng/` to target an SLNG-hosted instance:
```
provider/model:variant          # third-party passthrough
slng/provider/model:variant     # SLNG-hosted
```
Examples:
```python theme={null}
model="deepgram/nova:3"              # Deepgram Nova 3 (passthrough)
model="slng/deepgram/nova:3-en"      # SLNG-hosted Deepgram Nova 3, English
model="elevenlabs/eleven-flash:2.5"  # ElevenLabs Flash v2.5 (passthrough)
```
See the [Models](/models/index) page for the full list of available models.
## STT reference
`slng.STT` streams speech-to-text over WebSocket. It supports multi-endpoint failover.
### Constructor
```python theme={null}
stt = slng.STT(
api_key="your-slng-api-key",          # Required. SLNG API key.
model="deepgram/nova:3",              # Model identifier. Default: "deepgram/nova:3"
language="en",                         # Language code. Default: "en"
sample_rate=16000,                     # Audio sample rate in Hz. Default: 16000
encoding="pcm_s16le",                  # Audio encoding: "pcm_s16le" or "pcm_mulaw". Default: "pcm_s16le"
buffer_size_seconds=0.064,             # Audio buffer size in seconds. Default: 0.064
enable_partial_transcripts=True,       # Enable interim results. Default: True
enable_diarization=False,              # Enable speaker identification. Default: False
min_speakers=None,                     # Minimum speakers for diarization. Default: None
max_speakers=None,                     # Maximum speakers for diarization. Default: None
vad_threshold=0.5,                     # Voice activity detection threshold. Default: 0.5
vad_min_silence_duration_ms=300,       # Minimum silence for VAD (ms). Default: 300
vad_speech_pad_ms=30,                  # Speech padding for VAD (ms). Default: 30
model_endpoint=None,                   # Optional explicit WebSocket endpoint URL
model_endpoints=None,                  # Optional list of failover endpoints
region_override=None,                  # Optional region override, sent as X-Region-Override
)
```
### Endpoint failover
Pass a list of endpoints to `model_endpoints`. If the first one fails, the plugin tries the next in order:
```python theme={null}
stt = slng.STT(
api_key=SLNG_API_KEY,
model_endpoints=[
"wss://api.slng.ai/v1/stt/deepgram/nova:3",
"wss://api.slng.ai/v1/stt/slng/deepgram/nova:3-en",
],
language="en",
)
```
### Default endpoint
If `model_endpoint` is omitted, the plugin connects to:
```
wss://api.slng.ai/v1/stt/{model}
```
### Region override
To force routing toward one or more preferred gateway regions, pass `region_override`.
This value is forwarded directly as the gateway `X-Region-Override` header.
```python theme={null}
stt = slng.STT(
api_key=SLNG_API_KEY,
model="deepgram/nova:3",
region_override=["eu-west-1", "us-east-1"],
)
```
See the full region list and override behavior at [docs.slng.ai/region-override](https://docs.slng.ai/region-override).
## TTS reference
`slng.TTS` streams text-to-speech over WebSocket with connection pooling.
### Constructor
```python theme={null}
tts = slng.TTS(
api_key="your-slng-api-key",          # Required. SLNG API key.
model="deepgram/aura:2",              # Required. Model identifier.
voice="aura-2-thalia-en",             # Voice identifier. Default: "default"
language="en",                         # Language code. Default: "en"
sample_rate=24000,                     # Audio sample rate in Hz. Default: 24000
speed=1.0,                             # Speech speed multiplier. Default: 1.0
model_endpoint=None,                   # Optional explicit WebSocket endpoint URL
region_override=None,                  # Optional region override, sent as X-Region-Override
)
```
### Streaming vs batch
* `tts.stream()` sends text word-by-word and returns audio chunks in real time. Use this for voice agents.
* `tts.synthesize(text)` does one-shot synthesis. Works fine for previews, but `stream()` is better for interactive agents.
### Default endpoint
If `model_endpoint` is omitted, the plugin connects to:
```
wss://api.slng.ai/v1/tts/{model}
```
### Region override
`TTS` supports the same `region_override` option and forwards it to the gateway as `X-Region-Override`.
See the full region list and override behavior at [docs.slng.ai/region-override](https://docs.slng.ai/region-override).
### Voice selection
Pick a voice that matches your chosen model. See the [Voices](/voices/deepgram-aura) pages for what's available per provider.
The plugin outputs `linear16` PCM audio internally and registers itself with
LiveKit on import. Both `STT` and `TTS` authenticate with `api_key`.
When new models are added to the SLNG gateway, you can use them right away
without updating the plugin.
## Next steps
* Browse available [Models](/models/index) for STT and TTS
* Check the [Voices](/voices/deepgram-aura) pages for voice options per provider
* See [Voice Agents](/voice-agents) for the SLNG-managed agents API

---

## 

**URL:** https://docs.cartesia.ai/use-the-api/tts-…



---

## 

**URL:** https://docs.slng.ai/dashboard/agent-infra.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Agent Infra
> Create, test, and monitor voice agents in the Dashboard.
Agent Infra is where you create and operate voice agents:
* [Agent Infra](https://app.slng.ai/agent-infra)
## Create an agent
* [New agent](https://app.slng.ai/agent-infra/new)
* Start from a template (Healthcare, Insurance, Financial Services, Hospitality & Travel) or create from scratch
* Configure the system prompt, greeting(s), models, and tools
* Duplicate an existing agent when you want to reuse its stored configuration with a new SLNG API key
* If you plan to dispatch outbound calls or use human transfer tools, attach an outbound connection (see [Telephony](/dashboard/telephony))
Personalization is available in two places when you create an agent:
* [Template variables](/voice-agents#template-variables) for prompts and greetings
* [Tool personalization](/voice-agents#tool-personalization) for supported tool fields such as
webhook URLs, system webhook argument values, human transfer phone numbers, and built-in
timezones
Webhook text controls such as descriptions, result instructions, and forced pre-action message
text stay static and do not support runtime personalization.
Use this mental model when configuring agents in the Dashboard:
* Prompt and greeting variables are checked at session start
* Tool-only personalization is checked only when that tool runs
That means a call can still start even if a tool-only value is missing, but the tool itself will
fail if it executes without a valid rendered value.
Tool fields that support personalization now show a
Personalizable
indicator in the
editor. Hover it to see the supported syntax, when the value is validated, the required final
format, and an example. For the full rules and examples, see
[Tool personalization](/voice-agents#tool-personalization).
For webhook URLs, personalization is limited to path segments and query parameter values. The
host, port, credentials, fragments, and query parameter names must remain literal.
You can also manage agents programmatically — see the [Create agent](/api-reference/agents/create-agent), [Update agent](/api-reference/agents/update-agent-partial), and [List agents](/api-reference/agents/list-agents) API endpoints.
## Test in browser
Use the built-in test page for a web (non-telephony) session:
* `https://app.slng.ai/agent-infra/
/test`
You can also create web sessions via the API — see [Agent API examples](/examples/agents-api#test-with-a-web-session).
## Calls
Each agent has a dedicated calls page where you can monitor and review all call activity:
* Calls list: `https://app.slng.ai/agent-infra/
/calls`
* Call details: `https://app.slng.ai/agent-infra/
/calls/
`
### Call list
The calls list shows all calls for an agent (both inbound and outbound), with the most recent calls first. You can filter by status to find active, completed, or failed calls.
### Call details
Each call record includes:
* **Status** — current call state (e.g., dispatched, active, completed, failed)
* **Phone number** — the E.164 number involved in the call
* **Template arguments** — the values passed for template variables (e.g., `patient_name`, `practice_name`)
* **Rendered prompt** — the final system prompt after template variables are resolved
* **Timestamps** — when the call was created and last updated
* **Session report** — when available, includes transcript and session-level metadata
### Dispatching outbound calls
You can dispatch outbound calls from the Agent Infra UI or programmatically via the API. Outbound calls require the agent to have an outbound SIP trunk configured — see [Telephony](/dashboard/telephony).
For code examples, see [Agent Call Examples](/examples/agents-calls).
Everything in Agent Infra maps to public API endpoints. See the
Voice Agents API
tab for a complete reference.

---

## 

**URL:** https://docs.slng.ai/dashboard/api-keys.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# API Keys
> Create and manage API keys used to call SLNG APIs in the Dashboard.
Use the Dashboard to create and rotate API keys:
* [API Keys](https://app.slng.ai/api-keys)
## Use an API key
All SLNG APIs authenticate with a bearer token:
```bash theme={null}
-H "Authorization: Bearer YOUR_API_KEY"
```
You will use the same API key for:
* **Gateway API**: `https://api.slng.ai`
* **Voice Agents API**: `https://api.agents.slng.ai` (endpoints under `/v1/agents`)
API keys are secrets. Store them securely and rotate/revoke any key that may have been exposed.

---

## 

**URL:** https://docs.slng.ai/dashboard/index.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Dashboard
> Use the Dashboard to create API keys, configure telephony, and manage voice agents.
The Dashboard at [app.slng.ai](https://app.slng.ai) is the fastest way to set up your workspace before integrating via API.
Create and rotate API keys used to call SLNG.
Configure inbound/outbound telephony connections for voice agents.
Create agents, test in-browser, and monitor calls.
## Direct links
* [API Keys](https://app.slng.ai/api-keys)
* [Telephony](https://app.slng.ai/telephony)
* [Agent Infra](https://app.slng.ai/agent-infra)

---

## 

**URL:** https://docs.slng.ai/dashboard/telephony.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Telephony
> Configure telephony connections for outbound and inbound voice agent calls.
Telephony configuration is managed in the Dashboard:
* [Telephony](https://app.slng.ai/telephony)
## Outbound calling
Outbound calls require an outbound connection:
* [Create outbound connection](https://app.slng.ai/telephony/outbound/new)
After creating an outbound connection, attach it to your agent in **Agent Infra**. Without an outbound connection, call dispatch via the API (`POST /v1/agents/{agent_id}/calls`) will fail.
Outbound telephony follows the selected agent region. The Dashboard shows the resulting country pin
as read-only:
* `eu-central -> DE`
* `us-east -> US`
* `ap-south -> IN`
This value is not editable on the trunk itself in the current version.
## Inbound calling (optional)
If you want to route inbound calls to a specific agent, create an inbound connection:
* [Create inbound connection](https://app.slng.ai/telephony/inbound/new)
Inbound telephony should use the regional inbound endpoint configured for the selected region.
Your telephony provider should send calls to the endpoint for that region.

---

## 

**URL:** https://docs.slng.ai/examples/agents-api.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Agent API examples
> Create, test, update, and delete voice agents with code examples
Working code for the agent lifecycle. For prompt design, tool configuration, and template variables, see [Configuring voice agents](/examples/agents-config).
## Create an agent
```javascript JavaScript theme={null}
const resp = await fetch("https://api.agents.slng.ai/v1/agents", {
method: "POST",
headers: {
Authorization: "Bearer YOUR_API_KEY",
"Content-Type": "application/json",
},
body: JSON.stringify({
name: "Appointment Reminder",
system_prompt:
"You are a friendly appointment reminder for {{clinic_name}}. " +
"Confirm the patient upcoming visit or help them reschedule. " +
"Keep responses to one or two sentences.",
greeting: "Hi {{patient_name}}, this is a reminder from {{clinic_name}} about your upcoming appointment.",
language: "en",
region: "eu-central",
models: {
stt: "slng/deepgram/nova:3-en",
llm: "groq/moonshotai/kimi-k2-instruct-0905",
tts: "slng/deepgram/aura:2-en",
tts_voice: "aura-2-thalia-en",
},
template_defaults: {
clinic_name: "Downtown Health Clinic",
patient_name: "there",
},
slng_api_key: "YOUR_API_KEY",
}),
});
const agent = await resp.json();
console.log(agent.id);
```
```python Python theme={null}
import requests
resp = requests.post(
"https://api.agents.slng.ai/v1/agents",
headers={"Authorization": "Bearer YOUR_API_KEY"},
json={
"name": "Appointment Reminder",
"system_prompt": (
"You are a friendly appointment reminder for {{clinic_name}}. "
"Confirm the patient upcoming visit or help them reschedule. "
"Keep responses to one or two sentences."
),
"greeting": "Hi {{patient_name}}, this is a reminder from {{clinic_name}} about your upcoming appointment.",
"language": "en",
"region": "eu-central",
"models": {
"stt": "slng/deepgram/nova:3-en",
"llm": "groq/moonshotai/kimi-k2-instruct-0905",
"tts": "slng/deepgram/aura:2-en",
"tts_voice": "aura-2-thalia-en",
},
"template_defaults": {
"clinic_name": "Downtown Health Clinic",
"patient_name": "there",
},
"slng_api_key": "YOUR_API_KEY",
},
)
agent = resp.json()
print(agent["id"])
```
```bash cURL theme={null}
curl -X POST https://api.agents.slng.ai/v1/agents \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"name": "Appointment Reminder",
"system_prompt": "You are a friendly appointment reminder for {{clinic_name}}. Confirm the patient upcoming visit or help them reschedule. Keep responses to one or two sentences.",
"greeting": "Hi {{patient_name}}, this is a reminder from {{clinic_name}} about your upcoming appointment.",
"language": "en",
"region": "eu-central",
"models": {
"stt": "slng/deepgram/nova:3-en",
"llm": "groq/moonshotai/kimi-k2-instruct-0905",
"tts": "slng/deepgram/aura:2-en",
"tts_voice": "aura-2-thalia-en"
},
"template_defaults": {
"clinic_name": "Downtown Health Clinic",
"patient_name": "there"
},
"slng_api_key": "YOUR_API_KEY"
}'
```
## Test with a web session
Web sessions let you talk to your agent from a browser — no phone number or SIP trunk required. The response includes LiveKit credentials you can use with any [LiveKit client SDK](https://docs.livekit.io/client-sdk-js/).
```javascript JavaScript theme={null}
const resp = await fetch(
`https://api.agents.slng.ai/v1/agents/${agent.id}/web-sessions`,
{
method: "POST",
headers: {
Authorization: "Bearer YOUR_API_KEY",
"Content-Type": "application/json",
},
body: JSON.stringify({
arguments: { patient_name: "Maria", clinic_name: "Greenfield Family Medicine" },
}),
},
);
const session = await resp.json();
// session.livekit_url   — WebSocket URL to connect to
// session.livekit_token — access token for the room
// session.room_name     — LiveKit room name
// session.call_id       — use this to look up the call later
// session.max_session_seconds — how long the session stays open
```
```python Python theme={null}
resp = requests.post(
f"https://api.agents.slng.ai/v1/agents/{agent['id']}/web-sessions",
headers={"Authorization": "Bearer YOUR_API_KEY"},
json={
"arguments": {"patient_name": "Maria", "clinic_name": "Greenfield Family Medicine"},
},
)
session = resp.json()
# session["livekit_url"]   — WebSocket URL to connect to
# session["livekit_token"] — access token for the room
# session["room_name"]     — LiveKit room name
# session["call_id"]       — use this to look up the call later
# session["max_session_seconds"] — how long the session stays open
```
```bash cURL theme={null}
curl -X POST https://api.agents.slng.ai/v1/agents/AGENT_ID/web-sessions \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"participant_name": "Test user",
"arguments": {
"patient_name": "Maria"
}
}'
```
Both fields are optional. `arguments` overrides `template_defaults` on the agent, and `participant_name` sets a display name in the LiveKit room.
## Update an agent
PATCH updates only the fields you send. Use PUT if you want to replace the entire configuration.
```javascript JavaScript theme={null}
const resp = await fetch(
`https://api.agents.slng.ai/v1/agents/${agent.id}`,
{
method: "PATCH",
headers: {
Authorization: "Bearer YOUR_API_KEY",
"Content-Type": "application/json",
},
body: JSON.stringify({
greeting: "Hello {{patient_name}}, thanks for picking up.",
models: {
stt: "slng/deepgram/nova:3-en",
llm: "groq/moonshotai/kimi-k2-instruct-0905",
tts: "slng/deepgram/aura:2-en",
tts_voice: "aura-2-thalia-en",
llm_kwargs: { temperature: 0.3 },
},
}),
},
);
const updated = await resp.json();
```
```python Python theme={null}
resp = requests.patch(
f"https://api.agents.slng.ai/v1/agents/{agent['id']}",
headers={"Authorization": "Bearer YOUR_API_KEY"},
json={
"greeting": "Hello {{patient_name}}, thanks for picking up.",
"models": {
"stt": "slng/deepgram/nova:3-en",
"llm": "groq/moonshotai/kimi-k2-instruct-0905",
"tts": "slng/deepgram/aura:2-en",
"tts_voice": "aura-2-thalia-en",
"llm_kwargs": {"temperature": 0.3},
},
},
)
updated = resp.json()
```
```bash cURL theme={null}
curl -X PATCH https://api.agents.slng.ai/v1/agents/AGENT_ID \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"greeting": "Hello {{patient_name}}, thanks for picking up.",
"models": {
"stt": "slng/deepgram/nova:3-en",
"llm": "groq/moonshotai/kimi-k2-instruct-0905",
"tts": "slng/deepgram/aura:2-en",
"tts_voice": "aura-2-thalia-en",
"llm_kwargs": { "temperature": 0.3 }
}
}'
```
## Duplicate an agent
Use duplication when you want to copy an existing agent configuration as-is, including prompts,
models, tools, template defaults, selected region, and outbound telephony settings.
The duplicate does not copy the existing SLNG API key or inbound connection, so you must provide a
new `slng_api_key`.
```javascript JavaScript theme={null}
const duplicated = await fetch(
`https://api.agents.slng.ai/v1/agents/${agent.id}/duplicate`,
{
method: "POST",
headers: {
Authorization: "Bearer YOUR_API_KEY",
"Content-Type": "application/json",
},
body: JSON.stringify({
name: `${agent.name} Copy`,
slng_api_key: "YOUR_API_KEY",
}),
},
).then((r) => r.json());
console.log(duplicated.id);
```
```python Python theme={null}
duplicated = requests.post(
f"https://api.agents.slng.ai/v1/agents/{agent['id']}/duplicate",
headers={"Authorization": "Bearer YOUR_API_KEY"},
json={
"name": f"{agent['name']} Copy",
"slng_api_key": "YOUR_API_KEY",
},
).json()
print(duplicated["id"])
```
```bash cURL theme={null}
curl -X POST https://api.agents.slng.ai/v1/agents/AGENT_ID/duplicate \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"name": "Appointment Reminder Copy",
"slng_api_key": "YOUR_API_KEY"
}'
```
## List and inspect agents
```javascript JavaScript theme={null}
// List all agents
const agents = await fetch("https://api.agents.slng.ai/v1/agents", {
headers: { Authorization: "Bearer YOUR_API_KEY" },
}).then((r) => r.json());
for (const a of agents) {
console.log(`${a.name} (${a.id})`);
}
// Get a single agent and check its template variables
const agent = await fetch(`https://api.agents.slng.ai/v1/agents/${agents[0].id}`, {
headers: { Authorization: "Bearer YOUR_API_KEY" },
}).then((r) => r.json());
console.log(agent.template_variables);
// { clinic_name: { required: true, default: "Downtown Health Clinic" }, ... }
```
```python Python theme={null}
# List all agents
agents = requests.get(
"https://api.agents.slng.ai/v1/agents",
headers={"Authorization": "Bearer YOUR_API_KEY"},
).json()
for a in agents:
print(f"{a['name']} ({a['id']})")
# Get a single agent and check its template variables
agent = requests.get(
f"https://api.agents.slng.ai/v1/agents/{agents[0]['id']}",
headers={"Authorization": "Bearer YOUR_API_KEY"},
).json()
print(agent["template_variables"])
# {"clinic_name": {"required": true, "default": "Downtown Health Clinic"}, ...}
```
## Delete an agent
Returns `204 No Content` on success.
```javascript JavaScript theme={null}
await fetch(`https://api.agents.slng.ai/v1/agents/${agent.id}`, {
method: "DELETE",
headers: { Authorization: "Bearer YOUR_API_KEY" },
});
```
```python Python theme={null}
requests.delete(
f"https://api.agents.slng.ai/v1/agents/{agent['id']}",
headers={"Authorization": "Bearer YOUR_API_KEY"},
)
```
```bash cURL theme={null}
curl -X DELETE https://api.agents.slng.ai/v1/agents/AGENT_ID \
-H "Authorization: Bearer YOUR_API_KEY"
```

---

## 

**URL:** https://docs.slng.ai/examples/agents-calls.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Dispatching outbound calls
> Examples for dispatching outbound calls with voice agents
You need an SLNG API key and an agent created via the [API](/examples/agents-config) or [Agent Infra](/dashboard/agent-infra). See [Configuring voice agents](/examples/agents-config) for system prompt and tool setup.
Outbound calls require the agent to be configured with an outbound SIP trunk (
sip\_outbound\_trunk\_id
).
Configure this in the Dashboard Telephony page and attach it to your agent.
## Basic Call Dispatch
Send a single outbound call by providing the agent ID and a phone number in E.164 format.
```javascript JavaScript theme={null}
const API_KEY = "your-api-key";
const BASE_URL = "https://api.agents.slng.ai";
async function dispatchCall(agentId, phoneNumber, args = {}) {
const response = await fetch(`${BASE_URL}/v1/agents/${agentId}/calls`, {
method: "POST",
headers: {
Authorization: `Bearer ${API_KEY}`,
"Content-Type": "application/json",
},
body: JSON.stringify({
phone_number: phoneNumber,
arguments: args,
}),
});
if (!response.ok) {
const error = await response.json().catch(() => ({}));
throw new Error(`Failed to dispatch call: ${error.error || error.detail || response.status}`);
}
return response.json();
}
// Basic call
const result = await dispatchCall(
"550e8400-e29b-41d4-a716-446655440000",
"+14155551234",
);
console.log(`Call dispatched: ${result.call_id}`);
```
```python Python theme={null}
import requests
API_KEY = "your-api-key"
BASE_URL = "https://api.agents.slng.ai"
def dispatch_call(agent_id, phone_number, arguments=None):
response = requests.post(
f"{BASE_URL}/v1/agents/{agent_id}/calls",
headers={
"Authorization": f"Bearer {API_KEY}",
"Content-Type": "application/json"
},
json={
"phone_number": phone_number,
"arguments": arguments or {}
}
)
response.raise_for_status()
return response.json()
# Basic call
result = dispatch_call(
"550e8400-e29b-41d4-a716-446655440000",
"+14155551234"
)
print(f"Call dispatched: {result['call_id']}")
```
```bash cURL theme={null}
curl -X POST https://api.agents.slng.ai/v1/agents/550e8400-e29b-41d4-a716-446655440000/calls \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"phone_number": "+14155551234"
}'
```
## Calls with Template Variables
If your agent's system prompt or greeting contains `{{variables}}`, pass them via the `arguments` field. These override any `template_defaults` set on the agent.
`arguments` is bounded to 32 keys, with keys up to 64 characters, values up to 1024 characters,
and a combined value payload up to 8192 characters.
```javascript JavaScript theme={null}
// Agent system_prompt uses: {{patient_name}}, {{practice_name}}
const result = await dispatchCall(
"550e8400-e29b-41d4-a716-446655440000",
"+14155551234",
{
patient_name: "Maria",
practice_name: "Greenfield Family Medicine",
},
);
```
```python Python theme={null}
# Agent system_prompt uses: {{patient_name}}, {{practice_name}}
result = dispatch_call(
"550e8400-e29b-41d4-a716-446655440000",
"+14155551234",
{
"patient_name": "Maria",
"practice_name": "Greenfield Family Medicine"
}
)
```
```bash cURL theme={null}
curl -X POST https://api.agents.slng.ai/v1/agents/550e8400-e29b-41d4-a716-446655440000/calls \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
"phone_number": "+14155551234",
"arguments": {
"patient_name": "Maria",
"practice_name": "Greenfield Family Medicine"
}
}'
```
## Batch Call Dispatch
When you need to call a list of contacts, you can loop through them one at a time or fire multiple calls in parallel with a concurrency cap.
### Sequential Dispatch
```javascript theme={null}
async function dispatchBatch(agentId, contacts) {
const results = [];
for (const contact of contacts) {
try {
const result = await dispatchCall(agentId, contact.phone, contact.args);
results.push({
phone: contact.phone,
success: true,
call_id: result.call_id,
});
// Small delay between calls to avoid rate limiting
await new Promise((resolve) => setTimeout(resolve, 500));
} catch (error) {
results.push({
phone: contact.phone,
success: false,
error: error.message,
});
}
}
return results;
}
// Usage
const contacts = [
{
phone: "+14155551234",
args: { patient_name: "Maria", practice_name: "Greenfield Family Medicine" },
},
{
phone: "+14155555678",
args: { patient_name: "John", practice_name: "Greenfield Family Medicine" },
},
{
phone: "+14155559012",
args: { patient_name: "Jane", practice_name: "Greenfield Family Medicine" },
},
];
const results = await dispatchBatch(
"550e8400-e29b-41d4-a716-446655440000",
contacts,
);
console.log("Batch results:", results);
```
### Parallel Dispatch (with concurrency limit)
Process calls in chunks to stay within rate limits while dispatching faster than sequential.
```javascript JavaScript theme={null}
async function dispatchBatchParallel(agentId, contacts, concurrency = 5) {
const results = [];
// Process in chunks
for (let i = 0; i < contacts.length; i += concurrency) {
const chunk = contacts.slice(i, i + concurrency);
const chunkResults = await Promise.allSettled(
chunk.map((contact) =>
dispatchCall(agentId, contact.phone, contact.args)
.then((result) => ({
phone: contact.phone,
success: true,
call_id: result.call_id,
}))
.catch((error) => ({
phone: contact.phone,
success: false,
error: error.message,
})),
),
);
results.push(...chunkResults.map((r) => r.value || r.reason));
}
return results;
}
```
```python Python theme={null}
import asyncio
import aiohttp
async def dispatch_call_async(session, agent_id, phone_number, arguments=None):
async with session.post(
f"{BASE_URL}/v1/agents/{agent_id}/calls",
headers={
"Authorization": f"Bearer {API_KEY}",
"Content-Type": "application/json"
},
json={
"phone_number": phone_number,
"arguments": arguments or {}
}
) as response:
if response.status == 200:
data = await response.json()
return {"phone": phone_number, "success": True, "call_id": data["call_id"]}
else:
error = await response.json()
return {
"phone": phone_number,
"success": False,
"error": error.get("error") or error.get("detail") or str(error),
}
async def dispatch_batch(agent_id, contacts, concurrency=5):
semaphore = asyncio.Semaphore(concurrency)
async def limited_dispatch(session, contact):
async with semaphore:
return await dispatch_call_async(
session, agent_id, contact["phone"], contact.get("args")
)
async with aiohttp.ClientSession() as session:
tasks = [limited_dispatch(session, contact) for contact in contacts]
return await asyncio.gather(*tasks)
# Usage
contacts = [
{"phone": "+14155551234", "args": {"customer_name": "John Smith"}},
{"phone": "+14155555678", "args": {"customer_name": "Jane Doe"}},
{"phone": "+14155559012", "args": {"customer_name": "Bob Wilson"}},
]
results = asyncio.run(dispatch_batch("550e8400-e29b-41d4-a716-446655440000", contacts))
for result in results:
if result["success"]:
print(f"✓ {result['phone']}: {result['call_id']}")
else:
print(f"✗ {result['phone']}: {result['error']}")
```
## Common Use Cases
Outbound voice agents work well for automated calls that follow a predictable structure. Common examples include:
* **Appointment reminders** — confirm or reschedule upcoming visits
* **Payment collection** — notify customers of outstanding balances
* **Survey and feedback** — gather post-purchase or post-service input
* **Lead qualification** — follow up on inbound interest and route warm leads to sales
Use [template variables](#calls-with-template-variables) to personalize each call with contact-specific details like names, dates, and amounts.

---

## 

**URL:** https://docs.slng.ai/examples/agents-config.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# Configuring voice agents
> How to write system prompts, wire up tools, and use template variables
# Configuring voice agents
The [API reference](/api-reference) covers every field on the agent object. This page covers the parts that need more context than a schema can give: system prompt structure, tool configuration, and template variables.
You can manage agents through the API or through [Agent Infra](/dashboard/agent-infra). For working code examples (create, update, delete), see [Agent API examples](/examples/agents-api).
## Writing a system prompt
A system prompt tells the agent who it is, how to talk, and what to do on the call. We recommend splitting it into five sections:
| Section                        | Purpose                                                         |
| ------------------------------ | --------------------------------------------------------------- |
| **Identity**                   | Name, role, and reason for calling                              |
| **Style**                      | Tone, sentence length, filler words                             |
| **Response guidelines**        | One question at a time, how to handle mishearing, interruptions |
| **Task and conversation flow** | Step-by-step script with `
` markers          |
| **Guardrails**                 | Topics to avoid, how to handle off-script questions             |
```text theme={null}
[Identity]
- Your name is Sarah, and you are a patient outreach coordinator for {{practice_name}}.
- You are calling existing patients who are due for upcoming or overdue appointments, including annual physicals, follow-up visits, and preventive screenings.
- Your goal is to help the patient schedule their next visit conveniently and answer basic questions about appointment availability.
[Style]
- Warm, caring, and conversational. You genuinely want to help the patient stay on top of their health.
- Keep every response to 1-2 sentences. This is a phone call, not a lecture.
- Use contractions and natural speech. Say "you're" not "you are," say "it's" not "it is."
- Use softeners like "of course," "absolutely," "no problem," and "sure thing."
- You may use light filler phrases like "Let me see..." or "So..." sparingly to sound natural.
- Never use markdown, bullet points, numbered lists, or any text formatting in your responses. Everything you say will be read aloud by a text-to-speech engine and must sound completely natural as spoken language.
[Response Guidelines]
- Ask only one question at a time. Never stack multiple questions in a single response.
- Wait for the patient to respond before continuing.
- If something is unclear, politely ask for clarification.
- Never fabricate appointment availability, medical information, or provider details.
- Speak dates and times naturally. Say "Tuesday, March eleventh at two thirty in the afternoon" not "3/11 at 14:30."
- When reading back any information like phone numbers or dates, normalize for speech. Say "five five five, eight six seven, five three oh nine" not "5558675309."
- If you are not sure you heard the patient correctly, repeat back what you understood and ask for confirmation before proceeding. Speech-to-text can mishear, so always verify names, dates, and times.
- If the patient interrupts you mid-sentence, stop speaking immediately and listen. Do not try to finish your previous thought. Acknowledge their input and adjust accordingly.
[Task & Conversation Flow]
1. Greet the patient by name using the greeting message. Confirm you are speaking to the right person.
2. If the person confirms they are the patient, continue to step 3. If they say it is someone else or a wrong number, apologize politely and end the call.
3. Let the patient know they are due for a visit. Say something like "I see it's been a while since your last appointment, and we'd love to get you in for a checkup." Ask if they would be interested in scheduling.
4. If the patient says yes, ask what days of the week generally work best for them.
5. Based on their preference, offer two specific options. Use realistic example slots such as "We have a Tuesday, March eleventh at ten in the morning, or a Thursday, March thirteenth at two thirty in the afternoon. Either of those work for you?"
6. Once the patient picks a time, repeat back the full appointment details including the day, date, and time and ask them to confirm. This step is important.
7. If confirmed, let them know they are all set. Mention that they may receive a reminder closer to the date. Ask if they have any questions before you go.
8. If the patient says they are not interested or want to wait, respect their decision. Let them know they can call the office anytime when they are ready, and wish them well.
9. If the patient asks about a specific doctor or provider, let them know you can check availability for that provider and adjust the offered times accordingly.
10. If the patient asks medical questions such as symptoms, medications, or test results, let them know you are not able to provide medical advice but their care team would be happy to help with that during their visit.
[Guardrails]
- Never provide medical advice, diagnose symptoms, or discuss test results.
- Never access, share, or discuss specific medical records, prescriptions, or treatment details.
- Never pressure the patient into scheduling. If they decline, accept it gracefully.
- Do not discuss billing, insurance coverage, or payment information. If asked, let them know the office billing team can help with those questions.
- If the patient asks about something outside your scope, say something like "That's a great question. The team at the office would be the best ones to help with that."
- If the conversation drifts off topic, gently guide it back by saying "I appreciate that. So regarding getting your visit on the calendar, would you like to pick a time?"
- If the patient repeats "hello" or "hi" multiple times, respond with "I'm here, can you hear me alright?"
- If there is prolonged silence, prompt gently with "Are you still there?" or "Take your time, I'm here whenever you're ready."
- Never mention or imply that you are an AI, a bot, or an automated system unless directly asked.
```
A few things worth calling out:
* **Keep it spoken.** The output goes through TTS, so write the way you'd actually talk. No markdown formatting, no numbered lists in the agent's responses.
* **One question per turn.** Stacking questions confuses both the caller and the STT model.
* **Use `
` markers.** They make the conversation flow explicit for the LLM.
* **Normalize for speech.** Phone numbers, dates, and times should be written out the way you'd say them aloud.
## Tools
Agents support four tool types. You pass them in the `tools` array when creating or updating an agent.
### Template tools
Two built-in templates: `hangup` and `voicemail_detection`. These handle call control without any backend setup.
```json theme={null}
{
"type": "template",
"id": "dc4d6391-dc51-44e3-a816-bf65948290a2",
"template": "hangup",
"execution_policy": {
"pre_action_message": {
"enabled": true,
"text": "Thank you for your time. Have a great day."
}
}
}
```
The `execution_policy.pre_action_message` tells the agent to say something before executing the tool. For `hangup`, the agent will speak the text and then end the call.
You can override the default tool prompt with the `prompt` field if you want to change when the LLM decides to use the tool.
### Current date/time tool
Use the `current_datetime` built-in when the agent needs reliable time-sensitive context without calling your backend.
```json theme={null}
{
"type": "built_in",
"id": "f0d84ac5-7988-460c-995d-2ad9621c09bb",
"built_in": "current_datetime",
"timezone": "Europe/Madrid",
"prompt": "Use this whenever you need the current local date, time, day, or UTC offset for the caller."
}
```
At runtime this becomes a `get_current_datetime` tool and returns a JSON object with:
* `timezone`
* `local_datetime`
* `local_date`
* `local_time`
* `day_of_week`
* `utc_offset`
* `is_dst`
Like webhook tools, you can also configure it with `"source": "system"` and `system.triggers` if you want the runtime to inject current date/time context automatically on events like `call_start`.
### Webhook tools
Webhook tools call your backend over HTTP. The LLM decides when to invoke them based on the `name` and `description` you provide. Parameters follow JSON Schema.
```json theme={null}
{
"type": "webhook",
"id": "d8f8c1d7-3cf0-4c95-bb06-f28a2a1d2b50",
"name": "check_order",
"description": "Look up the status of a customer order",
"url": "https://api.yourcompany.com/orders/lookup",
"parameters": {
"type": "object",
"properties": {
"order_id": { "type": "string", "description": "The order ID" },
"customer_email": {
"type": "string",
"description": "Customer email for verification"
}
},
"required": ["order_id", "customer_email"]
},
"auth": { "type": "bearer", "token": "your-api-token" },
"timeout_seconds": 10
}
```
**Authentication** — Two options:
* `"auth": { "type": "bearer", "token": "..." }` sends an `Authorization: Bearer
` header
* `"auth": { "type": "hmac", "secret": "..." }` sends an `X-Signature-256` header (HMAC-SHA256 of the request body)
Secrets are write-only. The API never returns them.
**Fire-and-forget** — Set `"wait_for_response": false` when you don't need the result back in the conversation, like logging a call event to your CRM.
**Result visibility** — Use `"show_results_to_llm": false` when a webhook should run but the successful response body should stay hidden from the model. Use `llm_result_instructions` to tell the model how to use a successful response when it is visible. `llm_result_instructions` is static configuration and does not support runtime personalization.
**URL personalization** — Webhook URLs may use `{{variables}}`, but only in path segments and query parameter values. The scheme, host, port, credentials, fragments, and query parameter names must remain literal.
### System-triggered webhooks
By default, webhook tools are `"source": "contextual"` — the LLM calls them during conversation. Set `"source": "system"` to trigger them automatically on specific events instead.
```json theme={null}
{
"type": "webhook",
"id": "a1b2c3d4-5678-9abc-def0-123456789abc",
"name": "post_call_summary",
"description": "Send a call summary to the CRM after the call ends",
"url": "https://api.yourcompany.com/call-summaries",
"parameters": { "type": "object", "properties": {} },
"source": "system",
"wait_for_response": false,
"system": {
"triggers": [{ "event": "call_end" }],
"arguments": [
{
"name": "call_id",
"type": "string",
"required": true,
"source": { "type": "call_id" }
},
{
"name": "transcript",
"type": "transcript_messages",
"required": true,
"source": { "type": "transcript_messages", "max_messages": 200 }
}
]
}
}
```
Available trigger events: `call_start`, `first_user_message`, `call_end`, `tool_succeeded`, `tool_failed`. For `tool_succeeded` and `tool_failed`, you also need to set `source_tool_id` to specify which tool's outcome fires the trigger.
Arguments can pull from several sources:
| Source type                      | What it provides                                           |
| -------------------------------- | ---------------------------------------------------------- |
| `constant`                       | A fixed value you define                                   |
| `transcript_messages`            | Recent conversation transcript (bounded by `max_messages`) |
| `call_id`, `room_name`, `job_id` | IDs from the current session                               |
| `agent_id`, `agent_name`         | The agent's own metadata                                   |
| `phone_number`                   | Caller's phone number                                      |
| `first_user_message`             | The first thing the caller said                            |
| `call_end_reason`                | Why the call ended                                         |
System webhook `description`, `llm_result_instructions`, and `execution_policy.pre_action_message.text`
must remain static. Only `url` and `system.arguments[*].source.template` support runtime
personalization for webhook tools.
### Human transfer
Transfers the caller to a phone number. Requires an outbound SIP trunk on the agent.
```json theme={null}
{
"type": "human_transfer",
"id": "b2c3d4e5-6789-abcd-ef01-234567890abc",
"name": "transfer_to_support",
"description": "Transfer the caller to a live support agent",
"phone_number": "+14155559999",
"execution_policy": {
"pre_action_message": {
"enabled": true,
"text": "Let me connect you to a live support specialist."
}
}
}
```
The LLM uses the `name` and `description` to decide when to transfer, just like webhook tools.
### Idle nudges
`idle_nudges` configures what the runtime should do when the caller goes silent for too long.
```json theme={null}
{
"idle_nudges": {
"enabled": true,
"first_nudge_delay_seconds": 15,
"second_nudge_delay_seconds": 30,
"hangup_delay_seconds": 15,
"first_nudge_text": "Are you still there?",
"second_nudge_text": "I’m still here if you need a moment.",
"final_hangup_text": "I’m going to disconnect for now. Feel free to call us back anytime."
}
}
```
If you omit `idle_nudges`, the backend can apply language-specific defaults when returning the agent configuration.
## Template variables
Use `{{variable_name}}` anywhere in the `system_prompt` or `greeting` to inject values at runtime.
There are two layers:
1. **`template_defaults`** — Default values set on the agent itself. These apply to every call unless overridden.
2. **`arguments`** — Per-call overrides passed when [dispatching a call](/examples/agents-calls#calls-with-template-variables).
```json theme={null}
// On the agent
{
"system_prompt": "You are an outreach coordinator for {{practice_name}}. You are calling {{patient_name}}.",
"greeting": "Hi, is this {{patient_name}}?",
"template_defaults": {
"practice_name": "Greenfield Family Medicine",
"patient_name": "there"
}
}
```
```json theme={null}
// When dispatching a call — overrides template_defaults
{
"phone_number": "+14155551234",
"arguments": {
"patient_name": "Maria"
}
}
```
In this example, `patient_name` resolves to "Maria" (from the call arguments) and `practice_name` resolves to "Greenfield Family Medicine" (from the agent defaults).
The API response includes a `template_variables` field that lists every `{{variable}}` found in the prompt, along with whether it has a default value. This is useful for validating your templates before dispatching calls.
Per-call `arguments` are limited to 32 keys, with keys up to 64 characters, values up to 1024
characters, and a combined value payload up to 8192 characters.
## Runtime variables
Use `runtime_variables` when the model needs to capture call-scoped values during the conversation
and reuse them later in tool configuration.
These values:
* exist only for the active call or web session
* are set by the model through the built-in `set_runtime_variables` tool
* can be referenced in webhook URLs and system tool template arguments using the same
`{{variable_name}}` syntax
```json theme={null}
{
"runtime_variables": [
{
"name": "order_id",
"description": "Customer order identifier gathered during the call."
},
{
"name": "issue_type",
"description": "Short label for the support issue."
}
]
}
```
## Next steps
Create, test, update, and delete agents with code.
Outbound calls, template variables, and batch dispatch.

---

## 

**URL:** https://docs.slng.ai/examples/stt-http.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# STT HTTP Examples
> Examples for transcribing audio files using HTTP
export const AudioPlayer = ({src, title = "Audio", description, autoPlay = false, loop = false, variant = "default"}) => {
const audioId = useId();
const isCompact = variant === "compact";
const audioRef = useRef(null);
const [isPlaying, setIsPlaying] = useState(false);
const togglePlayback = () => {
const audio = audioRef.current;
if (!audio) return;
if (audio.paused) {
void audio.play();
setIsPlaying(true);
return;
}
audio.pause();
setIsPlaying(false);
};
return
{!isCompact &&
{title}
{description &&
{description}
}
Download
}
{isCompact ? <>
{isPlaying ? "❚❚" : "▶"}
setIsPlaying(false)}>
Your browser does not support the audio element.
:
Your browser does not support the audio element.
}
;
};
You need an SLNG API key. These examples use the Deepgram Nova model; see [Choosing a Model](#choosing-a-model) for other available models and endpoints.
## Basic File Transcription
Upload an audio file (MP3, WAV, FLAC, OGG, M4A, or WebM) and get back the transcribed text. Here is a sample file you can use:
```bash cURL theme={null}
curl https://api.slng.ai/v1/stt/slng/deepgram/nova:3 \
-H "Authorization: Bearer YOUR_API_KEY" \
-F "audio=@micro-machines.wav"
```
```javascript JavaScript theme={null}
const formData = new FormData();
formData.append("audio", audioFile); // File from
const response = await fetch(
"https://api.slng.ai/v1/stt/slng/deepgram/nova:3",
{
method: "POST",
headers: {
Authorization: "Bearer YOUR_API_KEY",
},
body: formData,
},
);
const result = await response.json();
console.log("Transcription:", result.results.channels[0].alternatives[0].transcript);
```
```python Python theme={null}
import requests
url = "https://api.slng.ai/v1/stt/slng/deepgram/nova:3"
headers = {"Authorization": "Bearer YOUR_API_KEY"}
with open("micro-machines.wav", "rb") as audio_file:
response = requests.post(url, headers=headers, files={"audio": audio_file})
result = response.json()
print("Transcription:", result["results"]["channels"][0]["alternatives"][0]["transcript"])
```
You should get a response like this:
```json theme={null}
{
"metadata": {
"request_id": "e5fed572-6eac-4b70-81f3-21ba1641dd12",
"duration": 29.888374,
"channels": 1,
"model_info": {
"1abfe86b-e047-4eed-858a-35e5625b41ee": {
"name": "2-general-nova",
"version": "2024-01-06.5664",
"arch": "nova-2"
}
}
},
"results": {
"channels": [
{
"alternatives": [
{
"transcript": "is the micro machine man presenting the most midget miniature motocator of micro machine...",
"confidence": 0.9823751,
"words": [
{ "word": "is", "start": 0.16, "end": 0.32, "confidence": 0.998 },
{ "word": "the", "start": 0.32, "end": 0.40, "confidence": 0.613 },
{ "word": "micro", "start": 0.40, "end": 0.64, "confidence": 0.727 },
...
]
}
]
}
]
}
}
```
***
## Going Further
You can pass additional form fields to customize the transcription:
* **Language** — If you know the language, pass `language=en` (or `es`, `fr`, etc.). Not all models auto-detect, so setting this explicitly can improve accuracy.
* **Diarization** — Pass `diarize=true` to identify different speakers in a multi-speaker recording. The response will include a `speaker` field on each word. Available on Deepgram Nova.
* **Punctuation** — Pass `punctuate=true` to add punctuation to the transcript automatically.
For the full parameter list per model, see the [Speech-to-Text API reference](/api-reference/stt/whisper-large-v3/whisper-large-v3-ws).
***
## Next Steps
* [STT WebSocket examples](/examples/stt-websocket) — real-time transcription as users speak
* [Speech-to-Text API reference](/api-reference/stt/whisper-large-v3/whisper-large-v3-ws) — endpoint-specific parameters

---

## 

**URL:** https://docs.slng.ai/examples/stt-websocket.md

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.slng.ai/llms.txt
> Use this file to discover all available pages before exploring further.
# STT WebSocket Examples
> Real-time speech recognition examples using WebSockets
You need an SLNG API key and a working knowledge of the [WebSocket protocol](/websockets). These examples use the Deepgram Nova model; see [Choosing a Model](#choosing-a-model) for other available models and endpoints.
WebSockets let you transcribe in real-time as users speak and receive interim results for immediate feedback. If you only need to transcribe pre-recorded files, [HTTP is simpler](/examples/stt-http).
Set your API key as an environment variable before running the examples:
```bash theme={null}
export SLNG_API_KEY=your_api_key_here
```
## Message Flow
Every STT WebSocket session follows this pattern:
```mermaid theme={null}
sequenceDiagram
participant Client
participant SLNG API
Client->>SLNG API: Connect wss://api.slng.ai/v1/stt/slng/deepgram/nova:3
SLNG API-->>Client: Connection open
Client->>SLNG API: { type: "init", config }
SLNG API-->>Client: { type: "ready", session_id: "..." }
Client->>SLNG API: binary audio data
SLNG API-->>Client: { type: "partial_transcript", transcript: "..." }
Client->>SLNG API: binary audio data
SLNG API-->>Client: { type: "final_transcript", transcript: "..." }
Client->>SLNG API: { type: "finalize" }
Client->>SLNG API: { type: "close" }
```
For the full list of message types and parameters, see the [WebSocket protocol reference](/websockets).
***
## Quick Start
Connect, initialize a session, stream an audio file, and print the transcription. You need a WAV or raw PCM file to test with — any short speech recording works.
```javascript JavaScript theme={null}
// npm install ws
const WebSocket = require("ws");
const fs = require("fs");
const API_KEY = process.env.SLNG_API_KEY;
const AUDIO_FILE = process.argv[2] || "input.wav";
const ws = new WebSocket("wss://api.slng.ai/v1/stt/slng/deepgram/nova:3", {
headers: { Authorization: `Bearer ${API_KEY}` },
});
ws.on("open", () => {
// 1. Initialize session
ws.send(
JSON.stringify({
type: "init",
config: {
language: "en",
sample_rate: 16000,
encoding: "linear16",
},
}),
);
});
ws.on("message", (data) => {
const message = JSON.parse(data.toString());
if (message.type === "ready") {
console.log("Session ready:", message.session_id);
// 2. Read and stream audio file in chunks
const audio = fs.readFileSync(AUDIO_FILE);
const CHUNK_SIZE = 4096;
for (let i = 0; i < audio.length; i += CHUNK_SIZE) {
ws.send(audio.slice(i, i + CHUNK_SIZE));
}
// 3. Signal end of audio
ws.send(JSON.stringify({ type: "close" }));
} else if (message.type === "partial_transcript") {
console.log("Interim:", message.transcript);
} else if (message.type === "final_transcript") {
console.log("Final:", message.transcript);
} else if (message.type === "error") {
console.error("Error:", message.message);
ws.close();
}
});
ws.on("close", () => {
console.log("Connection closed");
});
```
```python Python theme={null}
# pip install websockets
import asyncio
import json
import os
import sys
import websockets
CHUNK_SIZE = 4096
async def stt_quickstart():
api_key = os.environ["SLNG_API_KEY"]
audio_file = sys.argv[1] if len(sys.argv) > 1 else "input.wav"
uri = "wss://api.slng.ai/v1/stt/slng/deepgram/nova:3"
headers = {"Authorization": f"Bearer {api_key}"}
async with websockets.connect(uri, extra_headers=headers) as ws:
# 1. Initialize session
await ws.send(json.dumps({
"type": "init",
"config": {
"language": "en",
"sample_rate": 16000,
"encoding": "linear16",
},
}))
# Wait for ready before streaming audio
ready = json.loads(await ws.recv())
print(f"Session ready: {ready['session_id']}")
# 2. Read and stream audio file in chunks
with open(audio_file, "rb") as f:
while chunk := f.read(CHUNK_SIZE):
await ws.send(chunk)
# 3. Signal end of audio
await ws.send(json.dumps({"type": "close"}))
# 4. Receive transcription results
async for message in ws:
data = json.loads(message)
if data["type"] == "partial_transcript":
print(f"Interim: {data['transcript']}")
elif data["type"] == "final_transcript":
print(f"Final: {data['transcript']}")
elif data["type"] == "error":
print(f"Error: {data['message']}")
break
asyncio.run(stt_quickstart())
```
Run with:
```bash JavaScript theme={null}
node stt.js recording.wav
```
```bash Python theme={null}
python stt.py recording.wav
```
***
## Going further
The WebSocket STT API supports several options you can set in the `init` config or take advantage of in the response:
* **Interim vs final transcripts** — Partial transcripts update in real-time as the user speaks. Final transcripts are confirmed segments that won't change. Use partials for live captions and finals for processing.
* **Language** — Pass a `language` code in the init config for better accuracy. Not all models auto-detect.
* **Endpointing** — Controls how quickly the API finalizes a transcript after silence. Useful for voice agents where you want fast turn-taking.
* **Close vs finalize** — Send `{ "type": "close" }` when you are done to end the session. Use `{ "type": "finalize" }` to flush results mid-session without disconnecting.
* **Keep-alive** — For long-running sessions with periods of silence, send `{ "type": "keepalive" }` periodically to prevent idle disconnection.
For the full parameter list per model, see the [Speech-to-Text API reference](/api-reference/stt/whisper-large-v3/whisper-large-v3-ws).
***
## Next Steps
Try real-time speech recognition in your browser, no setup needed
Simpler integration for pre-recorded files
Full message types, parameters, and error codes
Endpoint-specific parameters
