# Lyria 4

🚨 NEW AI MODEL RELEASE
🚨 NEW MODEL RELEASES · 🟠 P1 High

COMPANY:
Google (Gemini)

NEW MODEL:
Lyria 4
lyria-4

RELEASE INFORMATION:
• Announcement date: 15 December 2026
• Availability date: 15 December 2026
• Model category: New model release
• Availability status: Available (listed in the official model catalog)
• API access: Gemini API on the paid tier (no free tier) at $0.10 per request, using previous_interaction_id on the Interactions API or Part.thought_signature on generateContent

WHAT'S NEW:
• Generates 48 kHz stereo full-length songs between roughly 45 seconds to 5 minutes with default MP3 or opt-in WAV output.
• Supports instrumental audio references to condition new songs or directly edit uploaded instrumental tracks.
• Enables iterative song and stem editing across turns, including extending tracks, inpainting time windows, restyling, lyrics editing, and stem manipulation.
• Automatically embeds SynthID audio watermarking and C2PA provenance metadata into outputs.

📘 Explained
What was introduced: Google introduced Lyria 4 (lyria-4), a music generation model available generally in the Gemini API.
What it actually does: It generates 48 kHz stereo songs lasting 45 seconds to 5 minutes in MP3 or WAV formats, conditioning on text and instrumental audio uploads while providing stem-level editing, inpainting, and lyric modifications.
What problem it solves: It addresses limitations in track length, audio quality, and lack of iterative control or stem manipulation in automated music generation.
How it differs from before: Unlike lyria-3.5 and lyria-3-clip-preview which handle image-to-music and 30-second clips, Lyria 4 generates full-length songs with multi-turn stem and lyric editing, though it does not take vocal or image uploads.
Who benefits: Developers and creators building music generation or audio-editing applications.
Why creators and developers should care: Developers get API access to high-fidelity full song creation and surgical stem-level edits for $0.10 per turn with built-in watermarking and provenance.

COMPARISON WITH PREVIOUS MODEL:
Previous model: Lyria 3.5 (lyria-3.5)
New model: Lyria 4 (lyria-4)
How the previous model was chosen: named in the official sources (read by AI, quote checked)

🖼 Multimodal (official specs + company statement)
• Previous: in: Text and Image · out: Audio (MP3), Text (Lyrics)
• New: in: Text and Audio (purely instrumental uploads only; no vocal uploads or image · out: Audio (48 kHz stereo MP3 or WAV), Text (Song plan and lyrics) — Generates 48 kHz stereo full-length songs (45 seconds to 5 minutes) from text and instrumental audio references; produces MP3/WAV audio, song plan, and lyrics.

📏 Context window (official specs)
• Previous: 131,072 tokens
• New: 1,048,576 tokens

📤 Output limit (official specs)
• Previous: 65,536 tokens
• New: 65,536 tokens

🌍 Availability (official specs + company statement)
• Previous: listed as available
• New: listed as available — Generally available on the paid tier at $0.10 per request.

📈 Benchmarks
• Company-reported: none found in the official sources
• Independent: none collected (the agent only reads official sources)
(1/2)

WHAT ACTUALLY IMPROVED:
• Context window grows from 131,072 tokens to 1,048,576 tokens (official specs)
• New input types: audio (purely instrumental uploads only; no vocal uploads or image (official specs)
• Input types no longer listed: image (official specs, worse)
• Lyria 4 introduces full-length 48 kHz stereo song generation ranging from roughly 45 seconds to 5 minutes. (interpretation by gemini/gemini-flash-latest, from the sources above)
• It adds multi-turn editing features allowing stem manipulation, inpainting, and conditioning on instrumental audio references. (interpretation by gemini/gemini-flash-latest, from the sources above)
• Provenance tracking is integrated by default using SynthID and C2PA metadata. (interpretation by gemini/gemini-flash-latest, from the sources above)

WHAT HAS NOT BEEN ESTABLISHED:
• No evidence yet for: Architecture / family, Reasoning, Coding, Math & problem-solving, Tool use & agents, Speed & latency, API pricing
• Benchmark scores (none in the official sources)
• Independent benchmark results
• Unchanged: Output limit unchanged (65,536 tokens)

OFFICIAL SOURCES:
• Original announcement: not published yet (the release was found in the official docs)
• Official documentation: Gemini API release notes
• Model information / API page: Gemini API model list

WHY THIS MATTERS:
Lyria 4 brings full-length song generation and granular, stem-level iterative editing directly to the Gemini API. For AI creators, it transforms music generation from one-shot prompting into a practical multi-turn production workflow.

💡 CONTENT OPPORTUNITIES
Based on: Lyria 4
A. NEWS: Google Releases Lyria 4: Full-Length Music Generation and Stem Editing in Gemini API
Angle: Coverage of the general availability of Lyria 4, its pricing, and key features like stem editing and instrumental referencing.
Why it's interesting: It marks Google's first GA full-length music generation model with multi-turn editing APIs.
Research or testing needed: Review the pricing model ($0.10 per request) and test the API integration via the Interactions API and generateContent.

B. EDUCATION: How Iterative Stem Editing Works with Lyria 4 in the Gemini API
Angle: A technical walkthrough showing developers how to use previous_interaction_id or thought_signature to modify, inpaint, and swap stems.
Why it's interesting: Iterative audio generation requires understanding how multi-turn state is passed across API requests.
Research or testing needed: Examine the Music generation guide and Lyria prompt guide to build a clear code tutorial.

C. ANALYSIS: Lyria 4 vs Lyria 3.5: What Changed in Google's Music AI Stack?
Angle: Comparing the shift from short 30-second clips and RealTime experiments to paid full-length production and stem manipulation.
Why it's interesting: With lyria-realtime-exp shut down, developers need to understand trade-offs between real-time streaming and Lyria 4's multi-turn editing.
Research or testing needed: Test audio quality differences between 48 kHz stereo outputs (MP3 vs WAV) and verify reference audio conditioning behavior.

Ideas only. You decide what becomes a video or post.

VERIFICATION:
OFFICIAL CONFIRMED
not seen in any official catalog before; introduced by: Gemini API release notes (changelog), Gemini API model list (listed)
AI reading by gemini/gemini-flash-latest; 3 unsupported AI statements discarded

DELIVERY:
Pending Telegram confirmation.
(2/2)
