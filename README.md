# AI Content Workforce

## Context
As a Product Manager competing at a global level, my personal brand is a differentiator, and LinkedIn content is how I build it. Each post took about 4 hours, and most of that time went to work that doesn't add value for me: researching, reviewing formats and designing visuals. What does add value is reading, staying up to date, experimenting and sharing what I learn.

The solution is one AI agent that handles the operational work while I keep the thinking. It runs on [Hermes](https://hermes-agent.nousresearch.com/), an open agent harness, with a content playbook (strategy, voice guide, content calendar) that improves with every post.

<a href="content-workforce-loop-dark.png#gh-dark-mode-only"><img src="content-workforce-loop-dark.png" width="720" alt="AI Content Workforce loop: research, read and add insight, draft, sub-agent review, approve and publish, measure and learn, around a central content playbook"></a>
<a href="content-workforce-loop.png#gh-light-mode-only"><img src="content-workforce-loop.png" width="720" alt="AI Content Workforce loop: research, read and add insight, draft, sub-agent review, approve and publish, measure and learn, around a central content playbook"></a>

## My Role
- **Decided what to automate.** I split my content work into what adds value for me and what doesn't, and automated only the second part.
- **Kept a human in the loop.** A scheduled job finds sources, I read them and add my insight, and the agent drafts in my voice. Reviewer sub-agents check the draft against defined criteria before I give feedback, approve, and publish manually. I learn and share my own thinking instead of publishing AI slop.
- **One agent vs. an agent swarm.** A [previous AI Workforce experiment](https://www.linkedin.com/feed/update/urn:li:activity:7287439549830483970/) taught me that multiple agents work better in complex pipelines, while a single agent with multiple skills suits a simple flow: easier to maintain, and fewer tokens spent on handoffs.
- **Avoided lock-in.** I chose a model-agnostic harness instead of a single vendor's tool, so I can use different models for different needs and compare results.
- **Built a learning loop.** After each post, the system tracks metrics and proposes improvements to its own playbook, so knowledge compounds.
- **Feel the process before automating noise.** The system still has room to improve, and automation grows only where the process proves it.

## Impact
- **4 hours to 30 minutes per post**, now of pure focus.
- **3x publishing frequency.**
- **+30 followers** in the last 14 days.
- **+132% impressions** compared with the previous 90 days.

<!-- Metrics image -->

---
[Back to Robin's profile](https://github.com/robspuerta)
