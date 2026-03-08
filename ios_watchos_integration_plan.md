# Native iOS & watchOS Voice Integration Plan

## 🎯 Goal
Replace or supplement the VAPI (phone call) system with a truly native Apple ecosystem integration. This allows the user to raise their Apple Watch or use their iPhone to interact with OpenClaw via Siri, without dealing with phone call latency, VAPI costs, or dialing numbers.

## 🏗 Architecture
Instead of a telephony SIP trunk, we use **Apple Shortcuts**. Apple Shortcuts sync natively across iOS and watchOS, providing one-tap or Siri-activated access.

1. **Input (Apple):** Siri "Dictate Text" captures the user's voice and transcribes it locally using Apple's Neural Engine.
2. **Transport (Apple -> OpenClaw):** The Shortcut executes a "Get contents of URL" action. It sends the transcribed text as a JSON POST payload to our OpenClaw webhook (`ngrok` tunnel).
3. **Processing (OpenClaw):** A new endpoint (e.g., `/siri-webhook`) receives the text, passes it to a local LLM with the "Marvin" prompt and tools, executes any necessary memory reads/writes, and generates a text response.
4. **Output (OpenClaw -> Apple):** The webhook returns the raw text string.
5. **Playback (Apple):** The Shortcut uses the "Speak Text" action to read the response aloud via Siri's voice on the Watch or iPhone speaker.

## 🔒 Security
- **Header Authentication:** The Apple Shortcut will be configured to send a custom HTTP header (e.g., `Authorization: Bearer <SECRET_TOKEN>`).
- Since the Shortcut lives securely in the user's iCloud account, no caller ID spoofing is possible. If the token is missing or wrong, the webhook drops the request.

## 📝 Implementation Steps

### Phase 1: OpenClaw Backend Updates
- [ ] Add a `/siri` endpoint to `vapi_server.js` (or a dedicated `siri_server.js`).
- [ ] Implement an LLM call inside the endpoint that has access to the same tools (`list_knowledge`, `read_knowledge_file`, `append_to_file`).
- [ ] Format the output as a plain text string for Siri to easily read (avoiding markdown or complex formatting).

### Phase 2: Apple Shortcut Creation
The user will create a 3-step Shortcut on their iPhone:
1. **Dictate Text**: Set language to English.
2. **Get contents of URL**: 
   - URL: `https://<ngrok-url>/siri`
   - Method: `POST`
   - Headers: `Authorization: Bearer <SECRET>`
   - Body: JSON -> `{"prompt": "Dictated Text"}`
3. **Speak Text**: Speak the `Contents of URL`.

### Phase 3: Persona Tweaks
- *Trade-off:* We lose the Azure "Ryan" voice. We will have to select a suitably depressed British Siri voice in the iOS Settings (e.g., Siri Voice 1 or 2 in the UK English pack).
- The prompt will remain Marvin-esque, ensuring the text generated is still dry, witty, and brief.

## 📈 Advantages over VAPI
- **Zero Cost:** No Twilio or VAPI per-minute charges.
- **Native Watch Support:** Works directly from the wrist (Raise to Speak or complication tap).
- **Perfect Transcription:** Relies on on-device Apple transcription instead of streaming audio to Deepgram.
- **Speed:** No call setup time or SIP negotiation.
