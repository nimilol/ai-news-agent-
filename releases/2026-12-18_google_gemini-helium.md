# Gemini Helium

🚨 NEW AI MODEL RELEASE
🚨 NEW MODEL RELEASES · 🟠 P1 High

COMPANY:
Google (Gemini)

NEW MODEL:
Gemini Helium
gemini-helium

RELEASE INFORMATION:
• Announcement date: 18 December 2026
• Availability date: 18 December 2026
• Model category: New model release
• Availability status: Available (listed in the official model catalog)
• API access: Available on both free and paid tiers in Google AI Studio and the Gemini API across both the Interactions API and generateContent

WHAT'S NEW:
• Gemini Helium provides a unified 1M-token context window with a 64K-token per-request default.
• It features five configurable thinking levels: minimal, low, medium, high (default), and xhigh.
• The model defaults to 'auto' video processing, routing clips to static or agentic processing automatically.
• PDF processing defaults to page-image extraction only, with configurable content layers for extracted text.

📘 Explained
What was introduced: Gemini Helium (gemini-helium), generally available across Google AI Studio and Gemini API tiers.
What it actually does: Processes multimodal inputs within a 1M-token context window, supports configurable thinking levels (minimal to xhigh), routes video processing dynamically between static and agentic pipelines, and renders PDF page images.
What problem it solves: Eliminates client-side duration checks for video routing and reduces token overhead by extracting only page images from PDFs by default.
How it differs from before: Succeeds gemini-4-hydrogen by offering configurable thinking levels, a unified 1M context window, default auto video processing, and updated PDF extraction defaults.
Who benefits: Developers and creators building high-volume workloads, coding workflows, parallel subagents, and multimodal video/document pipelines.
Why creators and developers should care: It offers full general availability access with fine-grained control over reasoning computation and simplified media handling.

COMPARISON WITH PREVIOUS MODEL:
Previous model: Gemini 4 Hydrogen (gemini-4-hydrogen)
New model: Gemini Helium (gemini-helium)
How the previous model was chosen: named in the official sources (read by AI, quote checked)

🖼 Multimodal (official specs)
• Previous: in: Text, Image, Video, Audio, and [Documents](/docs/document-processing) (PDF, Office, OpenDocument) · out: Text
• New: in: Text, Image, Video, Audio, and [Documents](/docs/document-processing) (PDF, Office, OpenDocument) · out: Text

📏 Context window (official specs)
• Previous: 1,048,576 tokens
• New: 1,048,576 tokens

📤 Output limit (official specs)
• Previous: 65,536 tokens
• New: 65,536 tokens

🌍 Availability (official specs)
• Previous: listed as available
• New: listed as available

📈 Benchmarks
• Company-reported: none found in the official sources
• Independent: none collected (the agent only reads official sources)

💬 Qualitative claims by the company
• Helium delivers best-in-class intelligence with speed and efficiency for high-volume workloads, parallel subagents, computer use, coding, and complex everyday tasks.
(1/2)

WHAT ACTUALLY IMPROVED:
• Gemini Helium succeeds gemini-4-hydrogen, offering a unified 1M-token context window with a 64K default output token limit. (interpretation by gemini/gemini-flash-latest, from the sources above)
• It introduces five configurable thinking levels ranging from minimal to xhigh. (interpretation by gemini/gemini-flash-latest, from the sources above)
• Media handling is updated with automatic static/agentic video processing and streamlined default PDF page-image extraction. (interpretation by gemini/gemini-flash-latest, from the sources above)

WHAT HAS NOT BEEN ESTABLISHED:
• No evidence yet for: Architecture / family, Reasoning, Coding, Math & problem-solving, Tool use & agents, Speed & latency, API pricing
• Benchmark scores (none in the official sources)
• Independent benchmark results
• Unchanged: Context window unchanged (1,048,576 tokens); Output limit unchanged (65,536 tokens)

OFFICIAL SOURCES:
• Original announcement: not published yet (the release was found in the official docs)
• Official documentation: Gemini API release notes
• Model information / API page: Gemini API models

WHY THIS MATTERS:
Gemini Helium is generally available with 1M context tokens and five granular thinking levels for controlling reasoning depth. Developers also gain automated handling for long/short video processing and flexible PDF extraction layers without manual duration checks.

💡 CONTENT OPPORTUNITIES
Based on: Gemini Helium
A. NEWS: Google Releases Gemini Helium: 1M Context and Configurable Thinking Levels
Angle: Gemini Helium launches to GA across free and paid tiers in Google AI Studio and Gemini API as the successor to gemini-4-hydrogen.
Why it's interesting: It is a new model launch featuring built-in thinking controls and default auto video handling.
Research or testing needed: Verify API availability across Google AI Studio and check rate limits and pricing documentation.

B. EDUCATION: Mastering Gemini Helium: Configurable Thinking Levels and Auto Video Processing
Angle: A practical technical walkthrough showing how to adjust thinking levels from minimal to xhigh and use the new auto video processing mode.
Why it's interesting: Developers need to know how thinking levels affect output quality and how server-side video routing works.
Research or testing needed: Test API requests demonstrating differences across minimal, medium, high, and xhigh thinking levels, as well as AUTO media_processing on short vs long videos.

C. ANALYSIS: Gemini Helium Deep Dive: Token Economics and Document Processing Changes
Angle: Evaluating the performance and cost impact of the default page-image extraction versus page_text billing in PDFs, alongside high-volume workload claims.
Why it's interesting: Understanding token usage shifts in PDF handling and reasoning depth helps optimize API costs and speed.
Research or testing needed: Benchmark token usage differences between page_image and page_text layers and test execution latency on parallel subagent tasks.

Ideas only. You decide what becomes a video or post.

VERIFICATION:
OFFICIAL CONFIRMED
not seen in any official catalog before; introduced by: Gemini API release notes (changelog), Gemini API models (listed), Gemini API model list (listed)
AI reading by gemini/gemini-flash-latest; 3 unsupported AI statements discarded

DELIVERY:
Pending Telegram confirmation.
(2/2)
