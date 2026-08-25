# Day40_ABTalksOnAI - Output
Day40_ABTalksOnAI

Behind the scenes: how an AI resume-to-LinkedIn tool actually works

Been experimenting with building small AI-powered tools for job search workflows, and wanted to share the technical approach for anyone curious how these things are actually built (not just "prompt ChatGPT and hope").

How it works:

Input parsing — The tool accepts a resume (PDF/text) and optionally a target job description as unstructured input.
System prompt design — A carefully scoped system prompt defines the AI's role, tone, output format, and constraints (e.g., "rewrite in first person, preserve all metrics, never fabricate achievements, keep it under 200 words").
Structured generation — The model transforms resume bullet points into conversational, first-person narrative — collapsing formal language ("led cross-functional delivery") into natural speech, while explicitly retaining quantifiable proof points (%, $, timeframes).
Output formatting — Response is returned as clean, ready-to-post text with built-in structure: hook line, achievement highlights, reflective closer, call-to-action, hashtags.

The tech stack:

LLM layer: Claude (Anthropic) via the Messages API — handles the actual language transformation and reasoning
Prompt engineering: A fixed system prompt acting as the "brain" — defining scope, tone, and a strict output contract so results are consistent, not random
Interface layer: Lightweight HTML/CSS/JS front end — no frameworks required, just direct API calls with proper loading/error states
Optional structured output: JSON schemas can constrain the model's response so downstream tools (dashboards, templates, ATS-style scoring) can reliably parse it

Why this matters: The "magic" isn't the model alone — it's the combination of a well-designed prompt (the brain) and a purpose-built interface (the experience) that turns a general-purpose LLM into a specific, reliable tool. That's the actual skill in building useful AI products right now: less about the model, more about the scaffolding around it.

Happy to share more on prompt design or share the actual code if anyone's curious.

Wanted to share a small experiment: I gave an AI a single, detailed brief and asked it to act as a full product team — PM, conversation designer, prompt engineer, UX designer, and frontend developer, all at once.

What I gave it: A structured brief telling it to first interview me (one question at a time, multiple-choice so I wouldn't have to type essays) about what kind of assistant I wanted to build — the domain, the target user, the inputs, the output format, and the tone. Only after that interview was it allowed to actually build anything.

What I expected: Not just code — a genuine design process. I wanted it to think through the "brain" (the system prompt driving the AI's behavior, including edge cases like irrelevant input or missing info), then the "face" (a real, polished interface — not a generic chat box, but something purpose-built for the specific use case), and finally document its own reasoning so I could understand and extend it later.

What I got: A back-and-forth interview that felt more like working with a product manager than typing prompts into a box — followed by a complete, self-contained tool: a working system prompt, a live interface calling the Claude API directly, and a "how this was built" section explaining the design choices.

The bigger takeaway for me: the quality of what you get out of AI tools right now depends less on the model and more on how deliberately you structure the ask. Treat it like a mini spec, not a one-liner, and it behaves like a whole team.
