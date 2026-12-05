## Inspiration

Most startups do not fail because they cannot build. They fail because nobody needed what they built, and the founder found out too late. Testing an idea properly is slow (listing assumptions, digging for evidence, preparing interviews that do not lead the witness, re-reading notes honestly), so most founders skip it, or ask an AI that cheerfully tells them their idea is great.

We wanted the opposite: an agent that does the slow research work, and then hands every decision back to the founder, with the evidence in front of them.

## What it does

1. **Idea.** The founder describes the idea in a few sentences.
2. **Assumptions.** The agent lists 5 to 7 assumptions that must be true for the idea to work (desirability, feasibility, viability), with why each one is uncertain and what happens if it is wrong. **The founder edits, adds, picks and ranks up to 3.** Nothing continues until they do.
3. **Evidence.** For each ranked assumption, the agent plans searches designed to *disprove* it, reads the sources, and returns evidence **for and against**, each with a verbatim quote (translated if needed) and its link. The founder can dismiss any piece of evidence; the signal is recomputed.
4. **Interviews.** The agent writes an interview guide following *The Mom Test* (past behaviour, no pitching, no "would you buy?") and lists the tempting questions to avoid. **The founder talks to real people.** They paste their notes and a bias detector flags leading questions, hypotheticals, pitching, compliments taken as evidence, vague answers, and conclusions the facts do not back. It also extracts the facts actually learned.
5. **Verdict.** A summary of web and field evidence per assumption. **The founder chooses continue, pivot or stop and must write why.** The full report downloads as a PDF (Markdown also available).

## How we built it

- Next.js 16 + TypeScript, deployed on Vercel (free plan). No database: the session lives in the founder's browser.
- Every model call goes through one module (`src/lib/llm.ts`) that talks to OpenAI-compatible endpoints and falls back from Groq to Google Gemini to a local Ollama model when a free quota is reached. Every answer is validated against a schema (Zod), with one corrective retry.
- Evidence search: Tavily (free plan) for the web, the public Hacker News API for forums.
- Guardrails written in code, not left to the model:
  - every quote and every interview excerpt is checked word for word against its source; an invented quote is dropped and counted on screen;
  - the evidence signal (insufficient / leans supported / leans contradicted / mixed) is computed from verified evidence by a pure function, never by the model; fewer than 2 pieces of evidence means "insufficient evidence";
  - syndicated copies of the same article count once.


## Challenges we ran into

- **Free models invent quotes.** In early runs, up to 6 quotes per analysis did not exist in the source. We stopped trusting the model and verify every quote in code.
- **Free-tier limits.** Groq's free tier allows 8,000 tokens per minute: the agent waits when the provider asks it to, and falls back to Gemini when a quota is exhausted. The built-in example is precomputed so demo visitors spend no quota.
- **Language.** Sources are mostly in English while our users write in French: quotes are verified in the original language and shown translated, and one search per assumption is made in the founder's language to reach local sources.
- **Models retire fast.** Two of our planned models (Llama 3.3 on Groq, Gemini 2.5 Flash-Lite for new accounts) disappeared during the build; model names are configuration, not code.

## Accomplishments that we're proud of

- An agent that is useful precisely because it refuses to decide.
- On a synthetic biased interview with a 79-year-old widow, the detector flags the leading questions, the pitch, the compliment ("it's a lovely idea!") and the founder's own conclusion "Hypothesis validated", and it extracts the two facts that contradict it: she refused a home helper two years ago ("I don't like strangers in my kitchen") and a one-week visit from her grandson exhausted her.
- A complete run costs 0 EUR.

## What we learned

Making an AI agent reliable is mostly about what you do *not* let the model decide. And founders, like us, love hearing that their idea is good.

## What's next

From our first field test:
- Shipped the same week: the evidence step now opens with a plain-language guide, after a tester found it hard to follow.
- Test more than 3 assumptions per run. We tried 5, but on free-tier models it made runs slow and fragile, so we kept 3 until we can run assumptions in parallel without hitting rate limits.

And beyond:
- Export to Notion / Google Docs, and a shareable read-only report link.
- Track assumptions over time (re-test after new interviews).
- A fully local mode packaged for founders who cannot send their idea to any third party.

