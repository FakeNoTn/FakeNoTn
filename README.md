![Muhammad Ahmad — AI integration for web applications](assets/profile-header.png)

I build web applications that put models to work. In CalTrack, a food photo becomes a meal estimate. In FreshMart, a store owner can explore demand and sales forecasts alongside business data.

### CalTrack · Food recognition in the browser
I connected a React meal journal to Gemini and USDA food search. The photo workflow handles structured model responses and retries alternative models when an endpoint is unavailable or rate-limited. Users can also log a meal manually and review their nutrition history.

[Try CalTrack](https://caltrack-wheat.vercel.app) · [Explore the source](https://github.com/FakeNoTn/caltrack) · [Read the Gemini integration](https://github.com/FakeNoTn/caltrack/blob/main/src/services/geminiService.ts)

### FreshMart · Retail forecasting
I built the storefront and owner dashboard, trained NumPy models for demand classification and sales regression, and connected them through FastAPI. The source training CSV contains **1,017,209 retail records**. The model repository includes feature preparation, training code and parameters for inference.

[Open FreshMart](https://freshmart-eight-sand.vercel.app) · [Storefront source](https://github.com/FakeNoTn/freshmart) · [Forecasting API](https://github.com/FakeNoTn/retail-forecast-api)

### Local model console · Voice-enabled local inference
A Python terminal interface runs quantized Qwen3 4B locally. Faster-Whisper handles microphone input, Piper speaks replies, and a conversation can be exported to Word.

[Explore the console](https://github.com/FakeNoTn/local-model-console)

### More work
- [Resume builder](https://resume-showcase-coral.vercel.app) — Editable A4 layouts, job-specific tailoring and PDF export.
- [Apex Printer](https://apex-commercial-printing.vercel.app/) — Commercial printing storefront and operations portal.
- [MathDerive](https://github.com/FakeNoTn/math-derive) — A symbolic math workbench that explains each step.
- [Optimizer visualizer](https://github.com/FakeNoTn/optimizer-visualizer) — Compare Momentum and Adam on the same loss surface.

Based in Lahore, Pakistan. Available for remote web application, dashboard and API integration projects.
