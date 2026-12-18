## Babu Somasundaram

Principal Engineer & Architect. I've been building software for 17 years, and I'm still the
one writing the architecture docs and reviewing the pull requests.

I co-founded Upcomer, which raised $3.7M with Comcast Ventures leading, grew to 5 million
users and was acquired by Enthusiast Gaming. After that I spent two years as an enterprise
architect on T-Mobile's cloud security and compliance programme (via UST).

### What I built this year

Four live AI products, from the first architecture sketch to the production deploy:

- **[Consilo](https://consilo.ai)**: a team of AI agents for small-business marketing. I built
  the shared engine behind every agent: switching between AI models, pulling in the right
  context with pgvector retrieval, and waiting for a person's approval before anything goes
  public.
- **[Variotype](https://variotype.com)**: several AI models design the same screen side by
  side. I built the pipeline that runs them in parallel and streams results live, and the
  MCP server that lets coding agents use it directly.
- **[Kumiban](https://kumiban.com)**: a kanban board shared by people and their coding
  agents. I built the MCP server and REST API agents work through, real-time boards on
  Postgres, and decision gates where an agent stops and asks a person. Built in about ten
  days. Fair Source and self-hostable:
  [github.com/OGP-Labs/kumiban](https://github.com/OGP-Labs/kumiban).
- **[BuyerChatter](https://buyerchatter.com)**: finds people on Reddit and LinkedIn who are
  looking for what a business sells and drafts a reply, using cheaper models to sort and
  stronger ones to write.

Across the four: over 2,000 releases to production and more than 16,000 automated tests.
AI coding agents write much of the code, under a toolkit I built for them. The architecture,
the tests that define correct and the final call on what ships stay with me.

### Public code

- **[Kumiban](https://github.com/OGP-Labs/kumiban)**: the board above, Fair Source. One
  `docker compose up` runs the app, worker, Postgres and storage.
- **[Tamal](https://github.com/babus/tamal)**: read Malayalam in Tamil letters. An offline
  Chrome extension that converts Malayalam script to Tamil script.

### Open to new roles

Principal Engineer, Staff Engineer or Architect, where architecture, AI and cloud meet.
Based in Trivandrum, India.

---

[babu.work](https://babu.work/) · [LinkedIn](https://linkedin.com/in/babusomasundaram)
