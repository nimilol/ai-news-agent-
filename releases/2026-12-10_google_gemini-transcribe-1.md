# Gemini Transcribe 1

🚨 NEW AI MODEL RELEASE
🚨 NEW MODEL RELEASES · 🟠 P1 High

COMPANY:
Google (Gemini)

NEW MODEL:
Gemini Transcribe 1
gemini-transcribe-1

RELEASE INFORMATION:
• Announcement date: 10 December 2026
• Availability date: 10 December 2026
• Model category: New model release
• Availability status: released
• API access: Interactions API and generateContent API

WHAT'S NEW:
• Supports up to 8 hours of audio and word-level timestamps, 8-speaker diarization (up to 15 minutes), 1,000-term custom vocabulary, up to 93 languages, and Smart transcription with voice editing.

📘 Explained
What was introduced: Gemini Transcribe 1
What it actually does: Serves as a speech-to-text model for pre-recorded audio up to 8 hours with word-level timestamps, speaker diarization, custom vocabulary, and smart transcription.
What problem it solves: High costs and limitations in processing long-form audio and speaker attribution accurately.
How it differs from before: It acts as a drop-in upgrade from gemini-3.5-transcribe with 37% lower paid-tier pricing and supports up to 8 hours of audio, 8-speaker diarization, 1,000-term custom vocabulary, and up to 93 languages.
Who benefits: Developers and creators building audio transcription applications.
Why creators and developers should care: It lowers operational costs while providing advanced audio features like word-level timestamps and voice editing.

COMPARISON WITH PREVIOUS MODEL:
Previous model: Gemini 3.5 Transcribe (gemini-3.5-transcribe)
New model: Gemini Transcribe 1 (gemini-transcribe-1)
How the previous model was chosen: named by the company in the announcement — "tions API and generateContent API as a drop-in upgrade from gemini-3.5-transcribe. Supports up to 8 h"

🖼 Multimodal (official specs)
• Previous: in: Audio (up to 1 hour) · out: Text, Word annotations
• New: in: Audio (up to 8 hours) · out: Text, Word annotations (timestamps and speaker labels)

📏 Context window (official specs)
• Previous: 98,304 tokens
• New: 1,048,576 tokens

📤 Output limit (official specs)
• Previous: 32,768 tokens
• New: 262,144 tokens

🌍 Availability (official specs)
• Previous: listed as available
• New: listed as available

📈 Benchmarks
• Company-reported: none found in the official sources
• Independent: none collected (the agent only reads official sources)

💬 Qualitative claims by the company
• Paid-tier pricing is 37% lower than gemini-3.5-transcribe ($1.25 audio input / $7.50 text output per 1M tokens, ~$0.0032/min).

WHAT ACTUALLY IMPROVED:
• Context window grows from 98,304 tokens to 1,048,576 tokens (official specs)
• Output limit grows from 32,768 tokens to 262,144 tokens (official specs)
• New input types: audio (up to 8 hours) (official specs)
• Input types no longer listed: audio (up to 1 hour) (official specs, worse)
• Gemini Transcribe 1 was released as a drop-in upgrade from gemini-3.5-transcribe on the Interactions API and generateContent API. (interpretation by gemini/gemini-flash-lite-latest, from the sources above)
• It supports up to 8 hours of audio, word-level timestamps, 8-speaker diarization, 1,000-term custom vocabulary, up to 93 languages, and Smart transcription with voice editing. (interpretation by gemini/gemini-flash-lite-latest, from the sources above)
• Paid-tier pricing is 37% lower than the predecessor. (interpretation by gemini/gemini-flash-lite-latest, from the sources above)
(1/2)

WHAT HAS NOT BEEN ESTABLISHED:
• No evidence yet for: Architecture / family, Reasoning, Coding, Math & problem-solving, Tool use & agents, Speed & latency, API pricing
• Benchmark scores (none in the official sources)
• Independent benchmark results

OFFICIAL SOURCES:
• Original announcement: not published yet (the release was found in the official docs)
• Official documentation: Gemini API release notes
• Model information / API page: Gemini API models

WHY THIS MATTERS:
Gemini Transcribe 1 offers developers a drop-in upgrade for long-form audio processing with lower costs and new features like smart transcription and custom vocabulary. As an AI creator, you can leverage these capabilities for building more accurate voice applications and teaching advanced audio workflows.

💡 CONTENT OPPORTUNITIES
Based on: Gemini Transcribe 1
A. NEWS: Google Releases Gemini Transcribe 1
Angle: Covering the release of Gemini Transcribe 1, its API availability, and pricing changes.
Why it's interesting: It's a major model update for audio workloads with significant price drops.
Research or testing needed: Verify the exact cost savings and benchmark it against gemini-3.5-transcribe on long audio files.

B. EDUCATION: How to Use Gemini Transcribe 1 for Long Audio and Diarization
Angle: A tutorial on implementing the Interactions API and generateContent API for transcription.
Why it's interesting: Teaches developers how to integrate 8-hour audio support and speaker diarization.
Research or testing needed: Test code snippets for the Interactions API and verify speaker diarization limits up to 15 minutes.

C. ANALYSIS: Gemini Transcribe 1 vs. Predecessors: Cost and Feature Breakdown
Angle: Analyzing the 37% price reduction and new features like custom vocabulary and smart transcription.
Why it's interesting: Helps developers decide if migrating from gemini-3.5-transcribe makes financial and technical sense.
Research or testing needed: Compare output quality and latency between Gemini Transcribe 1 and gemini-3.5-transcribe.

Ideas only. You decide what becomes a video or post.

VERIFICATION:
OFFICIAL CONFIRMED
not seen in any official catalog before; introduced by: Gemini API release notes (changelog), Gemini API models (listed), Gemini API model list (listed)
AI reading by gemini/gemini-flash-lite-latest; 1 unsupported AI statements discarded

DELIVERY:
Pending Telegram confirmation.
(2/2)
