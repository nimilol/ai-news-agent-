# Gemini Transcribe Live 1

🚨 NEW AI MODEL RELEASE
🚨 NEW MODEL RELEASES · 🟠 P1 High

COMPANY:
Google (Gemini)

NEW MODEL:
Gemini Transcribe Live 1
gemini-transcribe-live-1

RELEASE INFORMATION:
• Announcement date: 10 December 2026
• Availability date: 10 December 2026
• Model category: New model release
• Availability status: Released
• API access: Gemini Live API

WHAT'S NEW:
• Provides lower turn-taking latency.
• Improves 8 kHz and 16 kHz telephony and noisy-environment accuracy.
• Supports a 1,000-term custom vocabulary.
• Includes coverage across 88 languages.

📘 Explained
What was introduced: Gemini Transcribe Live 1, a real-time streaming speech-to-text model on the Gemini Live API.
What it actually does: Streams text transcripts from raw audio input with support for 88 languages, 8 kHz and 16 kHz telephony audio, 1,000 custom vocabulary terms, and multi-turn voice editing for up to 10 minutes.
What problem it solves: High turn-taking latency and low speech recognition accuracy in noisy conditions or standard telephone line audio.
How it differs from before: Compared to gemini-3.5-transcribe-live, it offers lower turn-taking latency, better accuracy on noisy/telephony audio, a 1,000-term custom vocabulary, and voice editing capabilities.
Who benefits: Developers building live audio assistants, customer service telephony bots, and real-time transcription tools.
Why creators and developers should care: It serves as a drop-in upgrade that immediately enhances streaming voice experiences without requiring major architectural rewrites.

COMPARISON WITH PREVIOUS MODEL:
Previous model: Gemini 3.5 Transcribe Live (gemini-3.5-transcribe-live)
New model: Gemini Transcribe Live 1 (gemini-transcribe-live-1)
How the previous model was chosen: named by the company in the announcement — "ibe Live 1 on the Gemini Live API as a drop-in upgrade from gemini-3.5-transcribe-live. Delivers lower tur"

🖼 Multimodal (official specs)
• Previous: not established
• New: in: Streaming audio (raw 16-bit PCM, including 8 kHz and 16 kHz) · out: Streaming text transcripts (interim and finalized)

📏 Context window (official specs)
• Previous: 131,072 tokens
• New: 32,768 tokens

📤 Output limit (official specs)
• Previous: 65,536 tokens
• New: 8,192 tokens

⚡ Speed & latency (company statement)
• Previous: not established
• New: lower turn-taking latency

🌍 Availability (official specs)
• Previous: listed as available
• New: listed as available

📈 Benchmarks
• Company-reported: none found in the official sources
• Independent: none collected (the agent only reads official sources)

💬 Qualitative claims by the company
• Functions as a drop-in upgrade from gemini-3.5-transcribe-live.
• Delivers lower turn-taking latency and improved accuracy in telephony and noisy environments.
(1/2)

WHAT ACTUALLY IMPROVED:
• Context window shrinks from 131,072 tokens to 32,768 tokens (official specs, worse)
• Output limit shrinks from 65,536 tokens to 8,192 tokens (official specs, worse)
• Gemini Transcribe Live 1 focuses on improving live speech recognition in difficult conditions like noisy backgrounds and 8 kHz or 16 kHz phone calls. (interpretation by gemini/gemini-flash-latest, from the sources above)
• Turn-taking latency has been reduced, and sessions can now leverage a 1,000-word custom vocabulary across 88 supported languages. (interpretation by gemini/gemini-flash-latest, from the sources above)
• Multi-turn voice editing allows users to modify live transcripts interactively across sessions lasting up to 10 minutes. (interpretation by gemini/gemini-flash-latest, from the sources above)

WHAT HAS NOT BEEN ESTABLISHED:
• No evidence yet for: Architecture / family, Reasoning, Coding, Math & problem-solving, Tool use & agents, API pricing
• Benchmark scores (none in the official sources)
• Independent benchmark results

OFFICIAL SOURCES:
• Original announcement: not published yet (the release was found in the official docs)
• Official documentation: Gemini API release notes
• Model information / API page: Gemini API models

WHY THIS MATTERS:
For developers creating real-time voice agents, this release promises lower turn-taking latency and better accuracy on telephony audio. The inclusion of custom vocabulary and multi-turn voice editing makes live transcription far more adaptable to specialized domains and interactive workflows.

💡 CONTENT OPPORTUNITIES
Based on: Gemini Transcribe Live 1
A. NEWS: Google Drops Gemini Transcribe Live 1 for Real-Time Audio
Angle: Coverage of the newly released real-time transcription model on the Gemini Live API and its key upgrades.
Why it's interesting: Developers building voice agents need to know about drop-in upgrades that reduce latency and boost telephony transcription accuracy.
Research or testing needed: Check API pricing, rate limits, and documentation for the Live transcription guide.

B. EDUCATION: How to Use Custom Vocabularies and Voice Editing in Gemini Live API
Angle: A technical tutorial on setting up Gemini Transcribe Live 1, configuring the 1,000-term vocabulary, and implementing multi-turn voice editing.
Why it's interesting: Shows developers practically how to adapt the speech model to domain-specific jargon and enable interactive correction.
Research or testing needed: Test implementation details for the 1,000-term custom vocabulary format and examine how multi-turn voice editing commands are handled.

C. ANALYSIS: Testing Gemini Transcribe Live 1: Telephony Audio and Turn Latency
Angle: Hands-on benchmark evaluating real-world latency reductions and transcription accuracy on noisy 8 kHz phone calls.
Why it's interesting: Telephony audio has historically been challenging for speech models; verifying accuracy and latency improvements helps developers decide whether to upgrade.
Research or testing needed: Run side-by-side audio tests comparing gemini-3.5-transcribe-live and gemini-transcribe-live-1 on 8 kHz audio and noisy recordings.

Ideas only. You decide what becomes a video or post.

VERIFICATION:
OFFICIAL CONFIRMED
not seen in any official catalog before; introduced by: Gemini API release notes (changelog), Gemini API models (listed), Gemini API model list (listed)
AI reading by gemini/gemini-flash-latest; 2 unsupported AI statements discarded

DELIVERY:
Pending Telegram confirmation.
(2/2)
