# PROJECTS.md - Future & Active Projects

This file tracks larger initiatives, potential builds, and long-term goals.

## 🚀 Active / Scoping

### 🎙️ Real-Time Voice Interface (VAPI / WebRTC)
**Goal:** Enable full-duplex, interruptible voice conversations with OpenClaw (moving beyond async voice notes).
**Architecture:**
-   **Frontend:** Phone number (Twilio) or WebRTC client.
-   **Voice Layer:** VAPI (Voice AI Platform) or OpenAI Realtime API.
    -   *Pros:* Low latency, handles interruptions, emotion/speed control.
-   **Brain:** OpenClaw (via webhook/API).
-   **Auth:** Requires API keys (VAPI, Deepgram/11Labs, OpenAI).
**Action Items:**
-   [ ] Obtain VAPI API Key.
-   [ ] Define "Marvin" voice prompt for VAPI (system prompt sync).
-   [ ] Create a webhook endpoint in OpenClaw to handle the conversation context.
-   [ ] Test latency.

## 📋 Backlog / Ideas

### 🧠 "Claw Brain" Sync Improvements
-   **Goal:** Make the daily GitHub sync more robust (handle conflicts, better commit messages).
-   **Status:** Basic script (`scripts/brain_sync.sh`) running daily at midnight.
-   **Future:** Add a "restore" script to pull *down* changes safely.

### 🍽️ Menu Suggestion V2
-   **Goal:** Upgrade the existing menu agent to check local restaurant availability or grocery stock.
-   **Status:** Basic logic exists in `memory/dinners.md`.

### 📉 Financial Dashboard (MFI)
-   **Goal:** Visualize the data from `mfi_scan_results.md` into a web view or daily report.
-   **Status:** Scraper script exists.

### 🏠 Home Assistant Integration
-   **Goal:** Connect OpenClaw to Home Assistant for smart home control.
-   **Status:** Idea only.
