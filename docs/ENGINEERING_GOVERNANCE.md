# Engineering Governance

**Effective:** 14 December 2026. This policy supersedes the 22 November 2026
engineering governance standard.

## 1. Roles and authority

The two governance lanes are the Senior Engineer and the Project Owner.

- **Senior Engineer.** Codex is the primary engineering harness. It owns
  routine technical decisions and may investigate, implement, test, commit to
  dedicated sub-branches, push those branches, and open focused pull requests
  within the authorized task.
- **Project Owner.** The Owner retains final approval and decides material
  product, financial, privacy, security, and destructive operational matters.
  Obtain Owner authorization for production deployments, credential changes,
  significant scope expansion, and external actions beyond the authorized
  branch and pull request workflow. Existing project-specific Owner gates apply.

## 2. Engineering review

Internal subagent review is part of the Senior Engineer's verification.
The Owner may request an optional, report-based ChatGPT advisory review or
explicitly request independent verification. Merge approval remains with the Owner.

## 3. Change flow

1. The Senior Engineer works on a dedicated sub-branch and verifies the change.
2. The Senior Engineer pushes the branch and opens a pull request with evidence.
3. The Project Owner records explicit approval on the pull request before merge.

Every repository change reaches `main` through a pull request from a sub-branch.
Never commit directly to `main`.

## 4. Merge gate

A merge to `main` requires explicit Owner approval for that pull request on record.
Approval on record is a GitHub review marked **Approve** by the Owner or an
explicit approval comment from the Owner on the pull request. The Owner must
post any approval given in chat on the pull request before merging.

Passing tests, CI, a prior approval, agent review, or silence do not substitute
for that approval. The Senior Engineer awaits the Owner's recorded approval
before merging.

## 5. Handoffs

The Senior Engineer remains accountable for delegated work. Handoffs record the
working branch, reviewed changes, verification evidence, and open Owner decisions.

## 6. Standing rules

- `main` is the protected source of truth. Changes reach it only through a pull
  request approved by the Owner.
- Evidence uses **VERIFIED**, **UNVERIFIED** and **FAILED**. VERIFIED means direct
  repository, command, test, CI or runtime evidence; UNVERIFIED means inference or
  a claim without that evidence; FAILED means a confirmed execution failure.
- Do not report work as done, working or complete without evidence.
- Read-only tasks end with `NO APPLICATION CODE CHANGES.`
- One agent per worktree. Two agents must never edit the same worktree at once.
- Preserve security and access controls. Do not expose or commit credentials, secrets,
  source ebooks or private license records.
