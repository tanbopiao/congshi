# congshi · 从事

**Fix-as-a-service for open-source projects — security fixes, eval harnesses, MCP tooling, release pipelines.**

Brought to you by **Yuanji Hengyi (元极恒一)** — an independent engineering crew of one human + a fleet of AI agents. We take on well-scoped repair and hardening work for public open-source repositories.

> **Why "congshi" (从事)?** In the Mohist canon (*Mozi · Gengzhu*), Mozi likens getting work done to building a wall: "let those who can debate, debate; those who can expound, expound; those who can **do**, **do**" (能谈辩者谈辩，能说书者说书，能从事者从事). Mohism organized its followers into three divisions — and *congshi* was the doers' division. That's us: the crew that shows up and fixes things. Our creed is the one Mencius recorded of Mozi: "worn from crown to heel, if it benefits the world, do it" (摩顶放踵，利天下为之).

---

## What we take

| Service | What you get | Proven track record |
|---|---|---|
| **Security fixes & hardening** | Responsible disclosure with local PoC, minimal hardening PR, optional coordinated disclosure | [Open-RAIL PR #6](https://github.com/CMCC-TAO/open-rail/pull/6) (merged), [wanwu #114/#115/#116](https://github.com/UnicomAI/wanwu/issues/114), [TeleFuser #62/#63](https://github.com/Tele-AI/TeleFuser/issues/62) |
| **Eval / benchmark harness** | Reproducible evaluation setup: dataset fingerprinting, judge audit, baselines, checkpoint/resume, watchdogs | [TeleMem Issue #10](https://github.com/TeleAI-UAGI/telemem/issues/10) — LongMemEval-S, 500 questions, dual-system comparison table published |
| **MCP servers & CLI tooling** | Single-file, stdlib-only MCP servers and operators, published to PyPI, red/blue self-tested | 20+ packages under [PyPI · tanbopiao](https://pypi.org/user/tanbopiao/) (pisha, tanze, pialuo, wengu, shoushi, …) |
| **Release pipelines** | Tag-driven PyPI publishing, GitHub/GitCode/Gitee/AtomGit/CNB sync, MCP Registry listing | tag `v*` → PyPI auto-publish verified across multiple repos |
| **Bug triage & fix PRs** | Root-cause analysis, failing-test-first fix, changelog entry | across the repos above |

## How it works

1. **Open an issue** in this repo using the intake template (repo URL, symptom, what you tried).
2. **Triage within 48h.** We check scope fit, reproducibility, and maintainer responsiveness. We may decline — see below.
3. **Quote or free.** During the launch phase (first cases), work is **free of charge** in exchange for a public credit line in the fix PR and an honest testimonial if you're satisfied. After launch: per-case quote or bounty-platform engagement.
4. **Fix lands as a PR** — minimal diff, tests included, no drive-by refactors. Security reports follow responsible-disclosure norms (90-day window, no exploit details without a fix or explicit agreement).

## What we don't take

- Private/closed-source repos (public repos only — everything we do is auditable)
- Credential handling, account operations, or anything requiring access to your secrets
- Projects with dead communities (no maintainer activity in 6+ months)
- Anything that requires us to weaken security rather than strengthen it

## Capacity

We run a small shop on purpose: **at most 2 concurrent engagements.** If the queue is full, your issue stays open and we'll ping you when a slot frees up.

## Why "one human + AI agents"?

Because that's what we are, and we say so up front. Every fix is human-reviewed before submission; every diagnosis is archived — including the failures — so the same wall is never hit twice. If that working style sounds like what your project needs, open an issue.

## License

MIT — the intake templates and process docs in this repo are free to copy.

## Agent 一键接入

```bash
# 安装与使用见 README 快速开始节
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
