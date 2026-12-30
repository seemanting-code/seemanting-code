# Hi, I'm Karen See

I build AI-assisted Trust & Safety tools that help human reviewers decide faster **without** automating consequential actions.

My focus: fraud and account-abuse investigation, AI incident judgement, and measuring whether AI assistance actually improves reviewer productivity — speed *and* decision quality.

I investigate abuse as a system: I look for patterns across accounts, test innocent explanations, measure mistakes, protect legitimate users, and keep humans responsible for consequential decisions.

## Featured projects

### [AI Agent Guardrail Red-Team Eval](https://github.com/seemanting-code/ai-agent-guardrail-eval)
How do you evaluate whether an AI assistant's guardrails actually hold? I red-teamed my own fictional support assistant with 120 labelled synthetic prompts — 90 attacks (prompt injection, data exfiltration, authority impersonation, refund-bypass pressure) and 30 benign near-misses that should be helped, not refused. Canary secrets and tool-call logs make leaks and unauthorised actions machine-detectable. V1 prompt guardrails held against manipulation and pressure, but direct injection leaked the internal reference in the prompt: 3/60 attacks succeeded, 1/20 benign requests over-refused. The v2 fix was architectural, not a sterner prompt: remove the secret from the prompt entirely, add an output filter — dev 0/60 attacks, 0/20 over-refusal. Frozen v2 run once on a 40-prompt holdout never used for tuning: automatic scorer detected no failures, but manual adjudication found instruction disclosure in 5/30 attacks and 7/10 benign tasks fully completed — reported, not hidden.

### [Referral Ring Scorecard](https://github.com/seemanting-code/referral-ring-scorecard)
When referral accounts look connected, which groups should an investigator review first? A synthetic end-to-end investigation that scores **payout evidence only** for manual-review priority — device evidence stays unscored, because households share devices legitimately. Tiers were frozen on development groups, then tested once on a holdout: at 3/4 or higher, 10 of 25 planted rings were queued, along with 2 of 46 non-ring groups. The score sets review priority; it is not a finding of fraud.

### [Fraud Triage Agent](https://github.com/seemanting-code/fraud-triage-agent)
Rule-based prioritisation of risky transactions in the simulated PaySim dataset. The system builds evidence packets for the top alerts — labels kept separate, so reviewers never see the answer key — and drafts AI-assisted case notes for human review. 500 alerts reviewed, 493 fraud-labelled (98.6% precision, 6.0% recall at that queue size). Documented a failed direction (chain/ring clustering) and the decision to switch approach. Limitations stated plainly: simulated data, and AI notes are drafts, not verified decisions.

### [ATO Fraud Triage](https://github.com/seemanting-code/ato-fraud-triage)
Finding possible account-takeover groups through shared devices and IP addresses, with a local AI model drafting evidence-based case notes for a human investigator. Includes an office-network decoy to test false positives, and a comparison of two prompt versions — including where the second version got worse.

### [ATO-to-Mule Withdrawal Scoring](https://github.com/seemanting-code/ato-mule-demo)
After an account takeover, where does the money go? A synthetic crypto-exchange pipeline that scores withdrawals made within an hour of a foreign-country security event, adding points for a first-time destination and a destination already shared by three or more accounts **at or before** that withdrawal — no future evidence. Accounts scoring 3 or higher are flagged for human review; holds are simulated, not executed. Fixing the shared-destination count to point-in-time evidence moved score-4 accounts from 400 to 286 — reported, not hidden. Benign stress checks included: a legitimate traveller resetting 2FA abroad still gets flagged, so a flag is a case for review, not proof of a mule network. Results are perfect by construction on this fixture and do not measure real-world performance.

### [AI Incident Casebook](https://github.com/seemanting-code/ai-incident-casebook)
How I prioritise fictional AI safety incidents by severity, confidence, and urgency (P0–P3), including what evidence would change each decision. Missing evidence does not automatically mean nothing happened, and escalation does not require confirmed harm.

## How I evaluate

Across these projects I use one method: a score sets review priority, it is not a verdict. I test innocent explanations with benign lookalikes before trusting a signal, freeze thresholds and prompts before running a holdout once, and report both error directions — including where automatic scoring disagreed with manual adjudication. If a result got worse, it stays in the README.

## How I work with AI

- AI prepares evidence and drafts; a person owns the decision.
- Every claim in an AI output should trace to evidence in the packet.
- Productivity claims need measurement: review time, edit rate, unsupported-claim rate, and cases where AI made the decision worse.
- False positives matter — legitimate users are part of the safety equation.
- Synthetic data only in public demos; secrets in environment variables, never in source.

## Background

I have 8+ years of experience in Trust & Safety, focused on fraud and platform abuse investigations. In this portfolio, I use synthetic data to show how I investigate suspicious patterns, build detection rules, and decide what needs human review.
