# GPT-Live-1.2

🚨 NEW AI MODEL RELEASE
🚨 NEW MODEL RELEASES · 🟠 P1 High

COMPANY:
OpenAI (GPT)

NEW MODEL:
GPT-Live-1.2
gpt-live-1.2

RELEASE INFORMATION:
• Announcement date: 18 December 2026
• Availability date: 18 December 2026
• Model category: New model release
• Availability status: generally available
• API access: Available in the OpenAI API under v1/live/sessions by setting session.model to gpt-live-1.2 with video included in the WebRTC offer.

WHAT'S NEW:
• Native support for full-duplex video allows the model to listen, speak, and see at the same time.
• Supports screen sharing on iOS and Android to talk through visible on-screen tasks.
• Introduces 15 new voices in ChatGPT and 10 new voices in the API across multiple languages.
• Adds an API parameter `speech_eagerness` to tune conversation response pacing.

📘 Explained
What was introduced: GPT-Live-1.2, a voice model that provides native support for full-duplex live video and screen sharing.
What it actually does: It continuously listens, speaks, and analyzes incoming camera video frames or screen shares simultaneously, determining when to speak or pass complex reasoning tasks to frontier models.
What problem it solves: Previous voice models were limited to audio interaction and could not visually inspect physical surroundings or digital screens in real time during a call.
How it differs from before: It expands full-duplex capabilities from audio alone to simultaneous video and audio, and adds API controls like speech_eagerness to tune response speed.
Who benefits: End users wanting real-time step-by-step visual guidance, developers creating multimodal voice agents via WebRTC, and individuals with visual impairments needing live visual assistance.
Why creators and developers should care: Developers get an API interface (`v1/live/sessions`) where callers can share camera feeds over WebRTC without restarting sessions, allowing immediate creation of real-time visual troubleshooting agents.

COMPARISON WITH PREVIOUS MODEL:
Previous model: GPT-Live-1.1 (gpt-live-1.1)
New model: GPT-Live-1.2 (gpt-live-1.2)
How the previous model was chosen: named in the official sources (read by AI, quote checked)

🏗 Architecture / family (company statement)
• Previous: Full-duplex audio architecture, allowing the model to listen and speak at the same time.
• New: Extends full-duplex audio architecture to live video, continuously processing speech and video frames while listening, speaking, and seeing.

🧠 Reasoning (company statement)
• Previous: not established
• New: Better at reasoning through what has been said, following instructions, and delegating complex reasoning to frontier models.

🖼 Multimodal (official specs + company statement)
• Previous: in: audio, text · out: audio, text
• New: in: audio, text, video · out: audio, text — Accepts audio, text, and live video frames/screen sharing simultaneously.

⚡ Speed & latency (company statement)
• Previous: not established
• New: Supports adjustable response pacing via speech_eagerness parameter (low, medium, high).

🌍 Availability (official specs + company statement)
• Previous: listed as available
• New: listed as available — Default voice model for Plus, Pro, Business, and Enterprise users in ChatGPT, Codex, and Dots; available in the OpenAI API.

📈 Benchmarks
Company-reported (from the official announcement):
• ProactiveVideoQA (WEB+EGO subset): 50.6%
• Independent: none collected (the agent only reads official sources)
(1/3)

💬 Qualitative claims by the company
• GPT-Live-1.2 is OpenAI's smartest and most natural-sounding voice model yet.
• GPT-Live-1.2 scored higher than or tied every other model evaluated on 4 out of 5 video benchmarks.
• GPT-Live-1.2 scored higher than every other model on 4 out of 5 voice benchmarks.
• Outperformed GPT-Live-1.1 on most audio safety evaluations.

WHAT ACTUALLY IMPROVED:
• New input types: video (official specs)
• GPT-Live-1.2 adds native full-duplex video processing to audio, letting it observe live camera feeds or shared phone screens in real time. (interpretation by gemini/gemini-flash-latest, from the sources above)
• Developers can adjust conversation turn-taking pace using the new speech_eagerness parameter in the API. (interpretation by gemini/gemini-flash-latest, from the sources above)
• The model can delegate complex reasoning tasks to frontier models while continuing real-time audio and video interaction. (interpretation by gemini/gemini-flash-latest, from the sources above)

WHAT HAS NOT BEEN ESTABLISHED:
• No evidence yet for: Coding, Math & problem-solving, Context window, Output limit, Tool use & agents, API pricing
• Independent benchmark results

OFFICIAL SOURCES:
• Original announcement: OpenAI news
• Official documentation: OpenAI API changelog
• Model information / API page: OpenAI model catalog

WHY THIS MATTERS:
GPT-Live-1.2 merges full-duplex voice with live video feeds and screen sharing, enabling real-time visual assistance and interactive coaching directly via WebRTC in the API. For creators and educators, this shifts voice agents from turn-based audio chats into visual assistants that proactively respond to what is on screen or in front of the camera.

💡 CONTENT OPPORTUNITIES
Based on: GPT-Live-1.2
A. NEWS: OpenAI Releases GPT-Live-1.2: Full-Duplex Video and Voice Combined
Angle: Coverage of the launch of GPT-Live-1.2, its rollout across ChatGPT, Codex, and the API, and the retirement of Advanced Voice.
Why it's interesting: It introduces native live video and screen sharing into OpenAI's default voice experience and API.
Research or testing needed: Verify WebRTC video integration in the OpenAI API documentation and test screen-sharing latency on mobile.

B. EDUCATION: How Full-Duplex Video Works in GPT-Live-1.2
Angle: An architectural walkthrough explaining continuous speech/video processing, delegation to frontier models, and tuning conversation pacing with speech_eagerness.
Why it's interesting: Developers need to understand how full-duplex streaming differs from traditional turn-based multimodal request-response patterns.
Research or testing needed: Experiment with the `speech_eagerness` setting (low vs high) and test `session.delegation.responses.include_input_audio` in the API.

C. ANALYSIS: Hands-On with GPT-Live-1.2: Live Video Troubleshooting and Pacing Tested
Angle: A practical test evaluating real-time step-by-step guidance, speaker separation in noisy environments, and potential failure modes like skipped steps or small-text misreading.
Why it's interesting: OpenAI explicitly notes the model may make errors like missing quick movements or misreading small text, which developers must design around.
Research or testing needed: Run stress tests on hardware assembly and screen-share assistance to document error rates on rapid motions and fine text.

Ideas only. You decide what becomes a video or post.
(2/3)

VERIFICATION:
OFFICIAL CONFIRMED
not seen in any official catalog before; introduced by: OpenAI news (announcement), OpenAI API changelog (changelog), OpenAI model catalog (listed)
AI reading by gemini/gemini-flash-latest; 2 unsupported AI statements discarded

DELIVERY:
Pending Telegram confirmation.
(3/3)
