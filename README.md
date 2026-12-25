<div align="center">
  <a href="https://linkedin.com/in/viditarora18"><img src="assets/banner.svg?v=2" alt="Vidit Arora. Agents, Harnesses, Skills and Agentic RAG. Built, deployed, evaluated. Open to SDE and AI/ML internships, remote all year, on-site in summer 2027." width="100%"></a>
</div>
I am a B.Tech Software Engineering student at Delhi Technological University (DTU), class of 2029, with a CGPA of 9.6/10 and Department Rank 3 after two semesters 🦦. 

I build LLM agent systems with LangGraph and run deep learning experiments in Python and PyTorch. I also do the engineering around the model: harness, context, prompt and loop engineering, and I write agent skills for my own AI-assisted coding. Using them is how I get better at working with AI. In my projects, system one decision models such as Jev and Laya make the ranking and routing choices that need typed answers with probabilities. My research interest is the security of LLM-based agents.

I am open to SDE and AI/ML internships. Remote work is fine at any time of year, and I can work on-site anywhere in the world for summer 2027, across time zones. I am authorized to work in India and will apply for work authorization in other countries.

[LinkedIn](https://linkedin.com/in/viditarora18) · [Email](mailto:viditarora18@gmail.com) · [Resume](resume.pdf) · [Kaggle](https://www.kaggle.com/viditarora18) · [Hugging Face](https://huggingface.co/v1d1tt) · [Medium](https://medium.com/@v1d1tt) · [LeetCode](https://leetcode.com/u/viditarora/) · [Buy me a coffee](https://buymeacoffee.com/v1d1tt) · New Delhi, India

## What I work on

| Area | Range |
|---|---|
| AI, ML and DL | Computer vision, CNNs, RNNs and sequence models, transformers, audio and speech, image models, knowledge graphs, NLP, LLM agents, RAG (agentic, graph, self and adaptive), decision models (Jev, Laya), generative models, classical ML and forecasting |
| Agent engineering | Harness, Context, Prompt and Loop engineering, Agent skills, Evaluation Harnesses |
| Software engineering | Backend and APIs, full-stack web apps, databases, testing and CI, deployment. Intern and fresher roles now, growing toward senior-level ownership |

The projects below cover LLM agents, RAG, speech and sequence models, on-device ML and full-stack apps.

## Projects

<details>
<summary><b>Agentic Deep Research Console</b>: multi-agent RAG over 700+ arXiv papers, with a citation verifier</summary>

<br>

A research assistant over 700+ arXiv papers (2024 to 2026) on LLM agents. A Planner splits a question into searches, a Retriever queries a ChromaDB index, a Reflector critiques the evidence and can trigger a new search, and a Synthesizer writes the answer. A Citation Verifier enforces exact `[arxiv_id]` inline citations and removes claims it cannot support.

The harness runs 30 questions with the Planner, Reflector and Verifier each switchable. The repository documents the harness but reports no ablation results. The pipeline resumes from saved state after an interruption. It uses Gemini models and a Streamlit console that shows the execution trace.

[Repository](https://github.com/v1d1tt/agentic-deep-research-console)

</details>

<details>
<summary><b>Agent injection recognition</b>: do agents notice a prompt injection in their own reasoning? (archived study)</summary>

<br>

An exploratory study from my research internship at the AIMS Lab. When an agent resists a prompt injection, a benchmark score cannot say whether it spotted the attack or never saw it. I read the agents' own reasoning on two AgentDojo suites, banking and workspace, with three local open-weight models (deepseek-r1:14b, qwen2.5:14b and qwen2.5:7b). I built a rule-based recognition classifier and a tiered compliance signal for it.

In the banking runs no model showed recognition of the injection, and most resisted runs never mentioned the attack. The classifier agrees with my own labels on 60 traces (Cohen's kappa 0.75), but that check is in-sample and I am the only human annotator. The study has one run per scenario, no frontier model, and a file-name bug that changed some banking counts. Zarif et al. (October 2026) ran the same question on 33,000 trajectories, so I archived this study and did not submit it.

[Repository](https://github.com/v1d1tt/agent-injection-recognition)

</details>

<details>
<summary><b>Pulse</b>: five LangGraph agents that plan, write and guard social media posts</summary>

<br>

A hackathon team project. I wrote about nine tenths of the code. Scout finds trends, Strategist picks the posting time with a LinUCB bandit, Copywriter drafts three variants, Guardrail rejects drafts that drift from the brand voice, and Sentinel triages comments and pauses scheduled posts when sentiment turns negative. It uses FastAPI, PostgreSQL with pgvector, Redis and Next.js.

[Repository](https://github.com/v1d1tt/social-media-manager)

</details>

<details>
<summary><b>Talent-Bridge</b>: scores a cricket clip against pro players, shot by shot, and lets coaches find athletes</summary>

<br>

An athlete films a short bowling or batting clip. MediaPipe reads the body pose in the browser, so the video never leaves the phone. The Go server finds the phases of the action, lines it up with pro references of the same shot and camera view by dynamic time warping (written by hand), and gives a score, the closest pro and the faults to fix first. A coach agent built with Google ADK for Go and Gemini explains the result, but it can only use numbers and drills that the server gave it, and an eval in CI fails the build if it writes a number of its own. A shot is offered only when its pro references pass a leave-one-pro-out test. Athletes can opt in to a scouting list, and a coach sees their contact details only after the athlete accepts a request.

It started as a hackathon build in February 2026 that the team did not finish, and I rebuilt it in November 2026. It uses Go, SolidJS, PostgreSQL on Neon, Docker and Azure Container Apps, with Google sign-in, server-side sessions and CI that runs Go tests, Vitest and Playwright. Five shots have enough pro references to be offered today, all filmed side-on: fast bowling, off spin, leg spin, forward defence and cover drive. Front-on scores from 2D points are less exact, and guardian consent for under-18 athletes is self-declared.

[Repository](https://github.com/v1d1tt/talent-bridge) · [Live app](https://talent-bridge.livelyplant-beb9c42a.malaysiawest.azurecontainerapps.io)

</details>

<details>
<summary><b>Shrinkr</b>: a private file compressor in the browser, with my own C++ compression code in WebAssembly</summary>

<br>

A browser extension that compresses files on your own computer, with no server, no account and no network request. Every algorithm is my own C++, compiled to WebAssembly with Emscripten. Any file becomes a standard `.gz`, a `.zip` or my own `.shr` format. Max mode uses optimal parsing as a shortest path and block splitting, and is 8.2 % smaller than `gzip -9` on the Canterbury Corpus, within 0.2 % of zopfli. `.shr` uses an SA-IS suffix array, the Burrows-Wheeler transform and rANS, and is smaller than `bzip2 -9` in total. It also has a lossless PNG optimizer, lossy PNG with k-means and a k-d tree, a JPEG encoder with trellis quantization and a binary search to a size target, a FLAC encoder with Levinson-Durbin LPC, and an MP4 box parser with H.264 re-encode through WebCodecs. Each result is decoded again by my own decoders and checked by SHA-256, or SSIM and PSNR for lossy output.

Initially a team project for SSE, DTU, that used JavaScript libraries for every algorithm, and I rebuilt it alone in December 2026. One repo builds Chrome, Edge, Firefox and Safari, and CI runs GoogleTest, Vitest, Playwright and libFuzzer with sanitizers on every reader of untrusted files. It is not in the Chrome Web Store or the App Store, so Chrome and Safari users load the release ZIP by hand, and Safari opens a full tab instead of a popup. Max mode is slow by design.

[Repository](https://github.com/v1d1tt/Shrinkr), [Release v0.2.0](https://github.com/v1d1tt/Shrinkr/releases/tag/v0.2.0)

</details>

<details>
<summary><b>Yardstick</b>: a demo general store that shows every product at its true size, with a store engine in Rust</summary>

<br>

Most online stores show a ring and a sofa in pictures of the same size. Yardstick knows the width, depth and height of all 330 products, so it can draw a list at one scale, show a product next to a person or a door, and find what fits a gap in your room. Search reads limits such as `lamp under $60` or `desk max 120 cm wide` and corrects typing mistakes. The store also has a cart with undo, checkout, order tracking, returns and 3D views for 26 products.

One engine decides search, filters, prices, orders and stock. It is written by hand in Rust without a search or store library, compiled to WebAssembly, and runs in a Web Worker in the browser. The build writes 416 finished HTML pages with Vue. CI runs 86 engine tests, 547 unit tests and 157 Playwright tests, and Lighthouse on a phone gives 99 for the home page and 100 for a product page.

It began as a third-semester data structures project in C++, made with a classmate, and I rebuilt it in December 2026. It is a demo with no server: nothing is sold, orders and accounts stay in the browser, and the sign-in protects nothing. Photos and 3D models come from the Amazon Berkeley Objects dataset, and the names, prices and reviews are made up.

[Repository](https://github.com/v1d1tt/YardStick) · [Live app](https://yardstick-store.vercel.app)

</details>

<details>
<summary><b>Pluvial-AI</b>: 1st prize at the AIMS x Mireye hackathon (team of 3)</summary>

<br>

For a US address, an Investigator and a Skeptic argue over flood and soil risk, and an Adjudicator rules. Every claim must cite a sampled map point, and "unresolved" is an accepted verdict when the soil data cannot answer. After the hackathon the team rebuilt it to run on a laptop at no cost: Gemini free tier through the OpenAI Agents SDK, local Postgres, a monthly limit on paid map lookups, and saved runs that replay with no calls. The new backtest removed a time leak from the hackathon version. On 50 held-out Houston 311 cases it reaches 39% recall at 56% precision, and a plain repeat-complaint rule still does slightly better. The statistics are in an R and Quarto report.

[Repository](https://github.com/v1d1tt/Pluvial-AI)

</details>

<details>
<summary><b>Mamba-Dexformer</b>: separating up to five overlapping speakers with Mamba models</summary>

<br>

A 1D convolutional encoder, four Mamba blocks and two decoders extract one speaker per pass. Training uses OR-PIT loss on a two-to-five-speaker curriculum for 115 epochs.

The reported SI-SDR is 1.63, 3.38, 4.08 and 4.21 dB for two to five speakers, which is low in absolute terms. The useful result is the diagnosis. The two-speaker score is the lowest, which the README attributes to catastrophic forgetting under sequential curriculum training, and it proposes mixed-batch training. That control has not been run. I also published the Kaggle dataset [speech-sep-mixtures](https://www.kaggle.com/datasets/viditarora18/speech-sep-mixtures) (LibriMix extended to four and five speakers).

[Repository](https://github.com/v1d1tt/speech-separator)

</details>

<details>
<summary><b>Autoencoder-Testing</b>: how many numbers does a handwritten letter need? About 32</summary>

<br>

A controlled experiment on EMNIST letters. A 28×28 picture is 784 numbers. My best model, a residual CNN, squeezes it into 32 and redraws it, and a separate classifier still reads 93% of the redrawn letters, against 94.6% of the real ones. I compared six autoencoders (dense, CNN, residual CNN, skip CNN, VAE and VQ-VAE) and PCA over 84 runs, with the same training recipe and three seeds for each neural model. The skip model has the lowest error, but a swap test shows that it ignores its code and copies the letter through the shortcuts.

It began as a first-year project for the ML team of AIMS-DTU, as a Kaggle notebook and a PDF. I repeated it in December 2026 and corrected the conclusions that did not hold. It uses PyTorch, and a TypeScript page runs the trained models in the browser on a letter that you draw. The letters are small and grey, so the sizes do not carry over to photos, and the readable score depends on one classifier.

[Repository](https://github.com/v1d1tt/Autoencoder-Testing) · [Live demo](https://letters.viditarora.me/)

</details>

<details>
<summary><b>Opening Radar</b>: live job and internship finder, ranked by the Laya decision model</summary>

<br>

You set a role, a location, a level, keywords, an optional target company and an optional resume PDF. Opening Radar searches Greenhouse, Lever, Ashby, Workable and SmartRecruiters, reads up to 20 postings in parallel, and drops closed links and duplicates. A browser agent reads Internshala live, and a background agent reads a target company's careers page.

A rule-based check labels each posting a live opening, check before applying, or likely ghost job. It looks at talent-pool wording, post age, reposts, thin detail and a missing location, and ghost jobs rank lower. I used the Laya decision model ([open weights](https://huggingface.co/convaiinnovations/laya)), an open alternative to Jev, for the ranking. It scores role, location and level with probabilities, and checks your resume against each posting's requirement bullets. I serve it behind a Jev-compatible endpoint. Level and location act as gates, so a Berlin job or a VP role cannot outrank a Bangalore internship in an intern search. A separate mode opens the application form and lists its fields. It never types, uploads or submits.

I built it alone for the TinyFish x DTU workshop. The stack is Next.js, React, TypeScript, Tailwind and Vercel, with TinyFish Search, Fetch, Agent and Monitor. It has no automated tests, and the ranking weights are set by hand and not benchmarked. If Laya is unreachable, the app says so and ranks with fixed rules.

[Repository](https://github.com/v1d1tt/opening-radar) · [Live app](https://opening-radar.vercel.app)

</details>

<details>
<summary><b>Vaani-Setu</b>: offline literacy app for 2 GB Android tablets (team)</summary>

<br>

Built as a solution for SIH 2026 PS 42. I wrote about half of the code. It teaches literacy and numeracy under the PALASH programme and runs fully offline, using INT8 ONNX models for Hindi speech recognition, translation and speech synthesis.

[Repository](https://github.com/v1d1tt/Vernacular-Pedagogy)

</details>

<details>
<summary><b>Richard Feynman Digital Twin</b>: RAG agent over Feynman's lectures, books and letters</summary>

<br>

Built with LangGraph, ChromaDB, Gemini and Streamlit. It can write and run Python to draw diagrams, and it keeps long-term memory in SQLite.

[Repository](https://github.com/v1d1tt/richard-feynman-digital-twin)

</details>

<details>
<summary><b>Sports Insight Bot</b>: a cricket-first chat Analyst that draws fielding setups on an interactive ground</summary>

<br>

A chat app that answers sports questions and, for cricket, draws a field placement on an interactive Ground. You drag the fielders, and the page checks the field against the fielding restrictions as you move them. It also has a Wagon wheel for recording shots, voice input and image input. The first version (January 2026) stopped working when its model lost its providers on OpenRouter, so I rebuilt it in November 2026. The model, google/gemma-4-26b-a4b-it, was picked by a test of 6 models. A prompt-injection screen with a written policy checks risky input, and the app limits what one visitor can spend.

It uses Svelte 5, TypeScript, FastAPI and Vercel, and CI runs pytest, Vitest and Playwright tests. The model can still invent details in images, and the injection screen is a classifier that a new kind of attack can get past.

[Repository](https://github.com/v1d1tt/sports-insight-bot) · [Live app](https://sports-insight-bot.vercel.app)

</details>

## Research, leadership and competitions

- Research Intern in agentic AI security at the AIMS Lab, Department of Information Technology, DTU, under Prof. D.K. Vishwakarma, from June 2026 to present. My first study is finished and archived: [Refusal or Incompetence? Measuring Injection Recognition in Agent Chains of Thought](https://github.com/v1d1tt/agent-injection-recognition). No publication as of now.
- Co-Head of the Junior Council at AIMS, the AI & ML Society of DTU (a student society, separate from the AIMS Lab). I teach ML to juniors, with 20+ sessions planned for 100+ juniors, I volunteered in event management at the AWS Build with Bharat offline day, and I help organise BITCAMP, an agentic AI workshop and buildathon with TinyFish.
- Team Lead at Fresources @DTU, which runs the software department's academic resources on its site and a community of 4,000+ students.
- 1st prize (team of 3), AIMS x Mireye internal hackathon, with Pluvial-AI.
- Winner (team), BITS at Invictus '26, the DTU tech fest: three stages of competitive programming, CS fundamentals and an algorithmic treasure hunt.
- Top 10 finalist (team), ISRO Bharatiya Antariksh Hackathon 2026, working on SAR and other satellite imagery.
- Rank 2 of 47 in an intra-department Kaggle forecasting competition, and Rank 2 in a campus-wide Kaggle ML competition. Both are campus competitions, not official Kaggle medals.
- Wrote: [Software 1.0, 2.0, 3.0: Who Is Still at the Table?](https://medium.com/@v1d1tt/software-1-0-2-0-3-0-who-is-still-at-the-table-f92fe3488dfc), a Medium article on Karpathy's three kinds of software, based on his 2017 essay, his 2025 talk and a 2026 conversation.

## Stack

Python, C++, C, Go, Rust, TypeScript, SQL, R.  
LangGraph, Agent Harnesses and Skills, RAG, Jev and Laya decision models, Google AI Studio, Google ADK, OpenAI Agents SDK, PyTorch, Mamba, MediaPipe.  
FastAPI, Streamlit, Svelte, SolidJS, Vue, Gradio, Next.js, MapLibre, SQLite, PostgreSQL, ONNX Runtime, WebAssembly (Emscripten).  
Git, Linux, Docker, GitHub Actions, Vercel, Azure Container Apps, CMake, GoogleTest, libFuzzer, pytest, Vitest, Playwright and Quarto.
