# GPT-6.3 Astra

🚨 NEW AI MODEL RELEASE
🚨 NEW MODEL RELEASES · 🔴 P0 Critical · flagship

COMPANY:
OpenAI (GPT)

NEW MODEL:
GPT-6.3 Astra
gpt-6.3-astra

RELEASE INFORMATION:
• Announcement date: 11 December 2026
• Availability date: 11 December 2026
• Model category: New model release
• Availability status: available
• API access: Responses API and Chat Completions

WHAT'S NEW:
• Direct audio input is supported in the Responses API without requiring prior transcription.
• A video understanding tool allows the model to selectively inspect parts of a video, sample frames, or listen to audio.
• Persistent reasoning is available in beta with up to 24 hours per turn to use tools and iterate.

📘 Explained
What was introduced: OpenAI introduced GPT-6.3 Astra, available through the Responses API and Chat Completions.
What it actually does: It handles complex coding, visual design, and research, processes audio directly, inspects video segments via the `video_read` tool, and performs persistent reasoning up to 24 hours per turn.
What problem it solves: It removes the need to transcribe audio before querying sound details and enables models to tackle multi-step problems that take hours of iterative tool usage.
How it differs from before: It supports direct audio input without preprocessing, autonomous video frame inspection, and 24-hour persistent turns.
Who benefits: Developers and researchers building complex coding, multimodal video/audio systems, or autonomous agent workflows.
Why creators and developers should care: Developers can build long-running agents that self-correct over 24-hour execution windows and interact directly with raw audio and video streams.

COMPARISON WITH PREVIOUS MODEL:
Previous model: GPT-6.2
New model: GPT-6.3 Astra (gpt-6.3-astra)
How the previous model was chosen: named by the company in the announcement — "t transcribing the recording first. See how to migrate from GPT-6.2 Astra."

🖼 Multimodal (official specs)
• Previous: not established
• New: in: text, image, audio · out: text

📏 Context window (official specs)
• Previous: not established
• New: 1.05M tokens

📤 Output limit (official specs)
• Previous: not established
• New: 128K tokens

💰 API pricing (official specs)
• Previous: not established
• New: $8 input / $40 output per 1M tokens

🌍 Availability (official specs)
• Previous: not established
• New: listed as available

📈 Benchmarks
• Company-reported: none found in the official sources
• Independent: none collected (the agent only reads official sources)

💬 Qualitative claims by the company
• Flagship model for hardest projects.
• Suited for complex coding, visual design, and research.

WHAT ACTUALLY IMPROVED:
• GPT-6.3 Astra adds native audio comprehension to the Responses API without separate transcription steps. (interpretation by gemini/gemini-flash-latest, from the sources above)
• The model can interactively navigate video by choosing segments to inspect, sampling frames, and listening to audio. (interpretation by gemini/gemini-flash-latest, from the sources above)
• Persistent reasoning allows long-horizon execution of up to 24 hours per turn to autonomously test tools and self-correct. (interpretation by gemini/gemini-flash-latest, from the sources above)

WHAT HAS NOT BEEN ESTABLISHED:
• No evidence yet for: Architecture / family, Reasoning, Coding, Math & problem-solving, Tool use & agents, Speed & latency
• Benchmark scores (none in the official sources)
• Independent benchmark results
(1/2)

OFFICIAL SOURCES:
• Original announcement: not published yet (the release was found in the official docs)
• Official documentation: OpenAI API changelog
• Model information / API page: OpenAI model catalog

WHY THIS MATTERS:
GPT-6.3 Astra introduces 24-hour persistent reasoning turns that let autonomous agents iteratively build, test, and correct complex code and research tasks. It also eliminates audio transcription middleware and provides dynamic video frame sampling directly in the API.

💡 CONTENT OPPORTUNITIES
Based on: GPT-6.3 Astra
A. NEWS: GPT-6.3 Astra Released: 24-Hour Persistent Reasoning and Direct Audio API
Angle: Cover the launch of GPT-6.3 Astra in the Responses API and Chat Completions, highlighting persistent reasoning and video inspection.
Why it's interesting: It shows a major shift toward long-running autonomous agent turns and direct multimodal tool use.
Research or testing needed: Verify API pricing, rate limits, and latency implications of the 24-hour persistent reasoning beta.

B. EDUCATION: How GPT-6.3 Astra's video_read and Direct Audio Work
Angle: Explain how the model dynamically inspects video frames and queries audio without transcription pipelines.
Why it's interesting: Developers currently build complex preprocessing pipelines for audio and video that this API simplifies.
Research or testing needed: Test code examples using `video_read` and direct audio inputs within the Responses API.

C. ANALYSIS: 24-Hour Autonomous Turns: What Persistent Reasoning Changes for AI Agents
Angle: Analyze the practical implications of giving a model 24 hours per turn to test tools, verify work, and retry approaches.
Why it's interesting: It shifts AI development from immediate prompt-response exchanges to asynchronous, goal-oriented agent execution.
Research or testing needed: Design a benchmark task that tests whether the model effectively self-corrects and uses tool retries over extended reasoning periods.

Ideas only. You decide what becomes a video or post.

VERIFICATION:
OFFICIAL CONFIRMED
not seen in any official catalog before; introduced by: OpenAI API changelog (changelog), OpenAI model catalog (listed)
AI reading by gemini/gemini-flash-latest; 2 unsupported AI statements discarded

DELIVERY:
Pending Telegram confirmation.
(2/2)
