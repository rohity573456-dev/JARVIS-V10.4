JARVIS V10.5 — INDEPENDENT BRAIN CLEAN-SLATE

This branch removes all existing conversational AI providers and model runtimes so a new independent JARVIS brain can be designed and integrated cleanly.

REMOVED FROM THE APP
- Gemini chat provider and API-key settings.
- Groq chat provider and API-key settings.
- LiteRT-LM local model runtime and model-file loader.
- Gemini vision/image analysis.
- Gemini cloud embeddings and embedding worker.
- Provider-backed AI memory extraction/reflection.
- Encrypted provider-key storage that was only used by those integrations.
- Provider setup screens and hybrid-routing UI.

PRESERVED
- OpenWakeWord ONNX wake-word model and microphone foreground service.
- Speech recognition and text-to-speech.
- Existing local phone commands and custom commands.
- On-device long-term memory database, memory search, local semantic vectors, knowledge graph, tasks and reminders.
- Existing JARVIS UI, orb, dashboard, and other non-AI app functions.

CURRENT BEHAVIOUR
- JARVIS has no conversational LLM installed in this clean-slate branch.
- Recognized built-in phone commands continue to work.
- Other conversational requests return a clear independent-brain-in-development response.
- Background wake service retains its basic local command handling; it no longer calls any cloud or local LLM.

IMPORTANT
- This is a source-code cleanup milestone, not a completed independent AI brain.
- No API key is required or used by the removed AI integrations.
- Existing saved memory data is not intentionally deleted.
- Old Gemini embedding blobs, if any exist in a user's existing app database, are ignored by local retrieval; local on-device vectors remain supported.
- The wake-word ONNX asset is retained.

BUILD
- Android Gradle project; JDK 17 and Android SDK Platform 35.
- GitHub Actions workflow remains responsible for the existing wake-word native/runtime build setup.
- APK build and device testing must be run separately; source edits alone do not prove a successful APK.
