# Hi, I'm Sibi

I build things to find out how they work. Right now that means teams of AI agents that write software, and the harness that keeps them honest.

## Now: Coder Bee v3

Coder Bee is a small lab where a team of AI models writes, runs, tests and reviews code together. I started it in September 2026 and I'm on the third version.

- **It survives crashes.** Every model reply and tool result is recorded in [Temporal](https://temporal.io), so a restarted worker carries on from where it stopped.
- **"Done" gets checked.** A separate reviewer agent and the brief's own checks decide whether the work passes, not the agent that wrote it.
- **Any model can play.** The team runs on DeepSeek, GLM and Qwen models through OpenRouter, each in a seat I can swap in a config file.
- **It shows the bill.** Every run reports its tokens, cost and tool calls.

**What I learned last:** I gave the same task to the agents in two ways and scored each result on 15 hidden tests. When they worked as one team and reviewed each other, they passed all 15 in all four counted runs. When a lead handed out separate parts, the three counted runs scored 10, 0 and 6. It's one task and a small sample, but peer review caught bugs that a lone owner shipped.

The code is private while I build v3.

## Also on my bench

- **[Zero Adulteration](https://github.com/sibikrishnan/zero-adulteration-website)**: the website for my label selling the real, unadulterated version of everyday products, starting with milk. It's one HTML file with no framework.
- **[Gully](https://github.com/sibikrishnan/Gully)**: a platform for athletes and teams to challenge each other to matches, in TypeScript, Express and PostgreSQL. Sign-in is built and tested. The rest is paused.

## How I work

Build small, measure it, write down what broke, then build the next version.
