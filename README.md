# AI Code Review Pipeline on AWS Lambda MicroVMs

Event-driven, serverless AI code review: every `git push` to a feature branch launches a short-lived, isolated **AWS Lambda MicroVM** running **Claude Code (headless)**, which reviews the change and posts the findings straight onto the pull request.

> Built hands-on during the **AWS Lambda MicroVMs Workshop** (Module 2 – Event-Driven Coding Agents), December 2026.

---

## Result

A test pull request with deliberately insecure code was pushed. About **2 minutes later**, the MicroVM posted a full security review to the PR:

- **11 vulnerabilities detected**: SQL injection ×2, command injection ×3, path traversal ×2, hardcoded secrets ×2, `eval` remote code execution, plaintext password storage
- **Verdict:** "must not merge in its current state"
- **Extra insight:** it spotted that the "refactor" *removed* the only secure patterns, and recommended secret scanning (`gitleaks` / `trufflehog`) in CI

---

## Architecture

```
Developer git push (feature branch)
        │
        ▼
CodeCommit trigger
        │
        ▼
Lambda durable function  ── "the orchestrator" (checkpoint + replay)
  step 1: read PR metadata & diff          ✔ checkpointed
  step 2: launch Lambda MicroVM            ✔ checkpointed
  step 3: wait for callback  ⏸ (no compute cost while waiting)
        │
        ▼
Lambda MicroVM  ── "the worker" (isolated sandbox, own kernel)
  Claude Code headless reviews the diff
  posts review comment to the PR
  sends success/failure callback
        │
        ▼
  step 4: terminate MicroVM                ✔ checkpointed
```

### Why this design
| Choice | Benefit |
|---|---|
| **Ephemeral MicroVM per review** | Strong isolation between reviews; nothing left running, so no idle cost |
| **Durable function orchestrator** | Survives failures: a failed step retries alone instead of restarting the whole job |
| **Callback pattern** | The orchestrator sleeps for free while the AI works; the MicroVM wakes it when done |
| **State lives in the orchestrator, not the VM** | Every retry starts from a clean, reproducible sandbox |

---

## AWS services & tools used
- AWS Lambda **MicroVMs** (image, launch, terminate)
- AWS Lambda **durable functions** (`step`, `wait_for_condition`, `create_callback`)
- AWS CodeCommit (repo, branch trigger, pull requests)
- AWS SAM / CloudFormation (stack `durable-orchestrator`, `:live` alias)
- Amazon CloudWatch Logs + durable execution history (observability)
- IAM roles (least-privilege execution roles)
- Claude Code (headless mode) as the review agent

---

## What I did
1. Built a custom MicroVM image from a Dockerfile and launched my first MicroVM (Module 1)
2. Deployed the durable orchestrator stack and published the `:live` alias
3. Pushed a commit with planted security flaws to fire the trigger
4. Watched the run through CloudWatch Logs and `get-durable-execution-history`
5. Verified the AI review on the pull request's **Activity** tab
6. Cleaned up the trigger, MicroVMs and stack

### Useful commands
```bash
# Watch the orchestrator logs
aws logs tail /aws/lambda/$FUNCTION_NAME --follow --region $AWS_REGION

# List durable executions and inspect step-by-step history
aws lambda list-durable-executions-by-function --function-name $FUNCTION_NAME --region $AWS_REGION
aws lambda get-durable-execution-history --durable-execution-arn "<ARN>" --region $AWS_REGION

# Make sure no MicroVM is left running
aws lambda-microvms list-microvms --region $AWS_REGION
```

---

## Key learnings
- **MicroVMs** pair VM-level isolation with Lambda's pay-per-use model: they start from a snapshot in under a second and cost nothing when idle.
- **Durable functions** act like save points in a game: completed steps are skipped on replay, and waits don't bill compute.
- **Secure coding lessons from the review:** never hardcode secrets, always use parameterized SQL, avoid `shell=True` and `eval` on user input, and hash passwords with `bcrypt`/`argon2`.
- **Add secret scanning** (`gitleaks`) to every repo before publishing.

## Possible extensions
- Connect to **GitHub** via API Gateway + webhook signature verification
- Review files **in parallel**, one MicroVM per file
- Run **two agents** (logic + security) and merge their reports
- Notify results to Slack/email via the orchestrator

## Real-world uses
- Automated AI security review for small dev teams and agencies
- Per-client isolated AI agents (document processing, assistants) that cost nothing when idle
- Clean, throwaway CI/CD runners

---

**Author:** Md Mostafizur Rahman, Project Manager · AI Automation · IT Infrastructure
[LinkedIn](https://linkedin.com/in/md-mostafizur-rahman-a997883a4/) · [fizurpro.com](https://fizurpro.com)

*Workshop content and sample code belong to AWS; this repo contains my own notes, diagrams and screenshots.*
