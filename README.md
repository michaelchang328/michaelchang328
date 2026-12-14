<p align="center">
  <img src="assets/banner.svg" alt="Michael Chang — Software Engineer · AI Builder · Open Source" width="100%" />
</p>

### Hi, I'm Michael — I build useful things with AI.

I care about tools that turn messy real-world inputs into something you can trust: measurable, iterable, and ready to ship.

---

## Featured project

### [Oh-I-See](https://github.com/michaelchang328/Oh-I-See)

**Turn messy documents into structured answers you can trust — automatically.**

Open-source OCR & structured document extraction with auto-evaluation and iterative prompt + schema refinement.

<p align="center">
  <img src="assets/oh-i-see.png" alt="Oh-I-See extract UI: invoice viewer with iterative field results at 100% accuracy" width="100%" />
</p>

- Upload multi-page PDFs, images, HTML/XML, CSV, Markdown, or plain text — ground truth optional
- Score every field (`EXACT` / `NORMALIZED` / `PARTIAL` / `MISMATCH` / `MISSING`) with page-level bounding-box citations
- Auto-tune across rounds: lock 100%-passing fields, refine the system prompt and Pydantic field rules on a 70% seen / 30% holdout split
- Export production artifacts in one click: Python & JS extractors, Pydantic V2 model, JSON Schema, and the converged prompt
- Run locally with Docker (`docker compose up --build` → `http://localhost:8000`) or FastAPI + Vite; simulation mode works without an LLM key

---

## Interested in

AI agents · LLM apps · developer tools & automation · backend / system design · open source

---

Thanks for stopping by — always happy to talk about building reliable AI systems.
