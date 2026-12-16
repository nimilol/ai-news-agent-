# Gemini Decision 2

🚨 NEW AI MODEL RELEASE
🚨 NEW MODEL RELEASES · 🟠 P1 High

COMPANY:
Google (Gemini)

NEW MODEL:
Gemini Decision 2
gemini-decision-2

RELEASE INFORMATION:
• Announcement date: 15 December 2026
• Availability date: 15 December 2026
• Model category: New model release
• Availability status: v1beta
• API access: Decisions API (v1beta)

WHAT'S NEW:
• Evaluates text, images, video, audio, and PDFs with zero output tokens.
• Returns yes/no probabilities across [0, 1] and score confidence reflecting prediction clustering.

📘 Explained
What was introduced: Gemini Decision 2 on the Decisions API (v1beta).
What it actually does: Evaluates text, images, video, audio, and PDFs with zero output tokens, returning yes/no probabilities and score confidence.
Why creators and developers should care: Developers can obtain calibrated probabilities and score confidence directly across multimodal inputs without token generation latency or parsing.

COMPARISON WITH PREVIOUS MODEL:
Previous model: Gemini Decision 1 (gemini-decision-1)
New model: Gemini Decision 2 (gemini-decision-2)
How the previous model was chosen: named in the official sources (read by AI, quote checked)

🖼 Multimodal (official specs)
• Previous: in: Text, Image, Video, Audio, and PDF · out: Calibrated probabilities (yes/no, choice, and score, with 0 output tokens)
• New: in: Text, Image, Video, Audio, and PDF · out: Calibrated probabilities (yes/no, choice, and score, with 0 output tokens)

📏 Context window (official specs)
• Previous: 262,144 tokens
• New: 262,144 tokens

📤 Output limit (official specs)
• Previous: 1 tokens
• New: 1 tokens

🌍 Availability (official specs)
• Previous: listed as available
• New: listed as available

📈 Benchmarks
• Company-reported: none found in the official sources
• Independent: none collected (the agent only reads official sources)

💬 Qualitative claims by the company
• Score confidence reflects how tightly predictions cluster around score.

WHAT ACTUALLY IMPROVED:
• Gemini Decision 2 evaluates multimodal inputs and returns decision metrics without generating output tokens. (interpretation by gemini/gemini-flash-latest, from the sources above)
• It outputs calibrated probabilities on a [0, 1] scale along with score confidence. (interpretation by gemini/gemini-flash-latest, from the sources above)

WHAT HAS NOT BEEN ESTABLISHED:
• No evidence yet for: Architecture / family, Reasoning, Coding, Math & problem-solving, Tool use & agents, Speed & latency, API pricing
• Benchmark scores (none in the official sources)
• Independent benchmark results
• Unchanged: Context window unchanged (262,144 tokens); Output limit unchanged (1 tokens)

OFFICIAL SOURCES:
• Original announcement: not published yet (the release was found in the official docs)
• Official documentation: Gemini API release notes
• Model information / API page: Gemini API models

WHY THIS MATTERS:
Gemini Decision 2 provides calibrated probabilities and confidence scores for multimodal inputs with zero output tokens. This offers developers a fast and structured way to make automated decisions without parsing generated text.
(1/2)

💡 CONTENT OPPORTUNITIES
Based on: Gemini Decision 2
A. NEWS: Google Releases Gemini Decision 2 with Zero Output Tokens
Angle: Coverage of the Gemini Decision 2 launch on the Decisions API (v1beta) and its multimodal scoring capabilities.
Why it's interesting: It introduces a distinct API model designed for scoring and probability output rather than text generation.
Research or testing needed: Check API pricing, rate limits, and model calibration documentation.

B. EDUCATION: How Zero-Output-Token Decision Models Work
Angle: Explaining how calibrated probabilities and score confidence can be returned across multimodal inputs.
Why it's interesting: Teaches developers how to build classification and evaluation pipelines without standard text parsing.
Research or testing needed: Verify output format schemas and probability calibration behaviors.

C. ANALYSIS: Gemini Decision 2 vs. Gemini Decision 1
Angle: A comparison of features, calibration, and migration pathways between Decision 1 and Decision 2.
Why it's interesting: Helps developers evaluate if and when to migrate to Decision 2.
Research or testing needed: Test migration differences and benchmark performance across audio, video, and PDF inputs.

Ideas only. You decide what becomes a video or post.

VERIFICATION:
OFFICIAL CONFIRMED
not seen in any official catalog before; introduced by: Gemini API release notes (changelog), Gemini API models (listed), Gemini API model list (listed)
AI reading by gemini/gemini-flash-latest; 2 unsupported AI statements discarded

DELIVERY:
Pending Telegram confirmation.
(2/2)
