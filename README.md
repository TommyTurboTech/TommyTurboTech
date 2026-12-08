# Thomas Hurd

Applied AI engineer and founder of [AuraLogic Inc.](https://auralogicinc.com). I build AI products end to end and run them in production. By day I am one of the firmware architects on an airborne networking design, where I also support our customer's engineers through integration.

Most of my repos are private because they run live businesses. The work itself is public:

- **[dance-directory.com](https://dance-directory.com)**: a live directory of Latin dance events in New York that now sells event tickets. An LLM pipeline (crawl, extract, review, publish) feeds it from social and web sources, an agent clears the review queue every night, and every correction can be reverted. TypeScript, React, Express, Postgres, Stripe.
- **[MealConductor](https://mealconductor.com)**: meal planning for restricted diets, launching to the public. Deterministic allergen screening makes every safety decision, so the model never grades its own output.
- **[OssaCo](https://ossaco.app)**: a voice AI receptionist for home-services businesses. A client's agent will not deploy until it passes a certified set of simulated calls.
- **A multi-agent operations system** in Python on Claude that runs AuraLogic day to day. Tool permissions, sandboxes and approval gates are enforced in code, not prompts, and deterministic checks decide whether work was actually done.

**How I build:** daily with Claude Code, Codex and Antigravity. I own the architecture and review, every change goes through a pull request, and tests gate every merge.

**Background:** 8+ years in aerospace and defense (FPGA, IEEE 802.1 TSN, DO-254), pre-sales demos and customer design reviews. BSEE and MBA, University at Buffalo.

Happy to walk through any of it live. [LinkedIn](https://www.linkedin.com/in/thomasphurd)
