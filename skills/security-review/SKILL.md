---
name: security-review
description: >-
  Review existing web applications for security, correctness, and architecture
  with Lightscale AI Run (~750 rules), clarify open intent questions, verify
  fixes, run optional sandbox hardening or a rebuild on Lightscale AI, and
  create or update compiler-checked Lightscale AI apps.
---

# Lightscale AI — Security Check & Compiler-Checked App Building

Use the connected `lightscale_ai` MCP server when the user asks to:
- Check an AI-built or hand-written web app for security holes and production readiness with Lightscale AI Run (stop after the review if that is all the user wants — no lock-in).
- Optionally run a free fit check (`check_port_fit`) and rebuild the reviewed app on Lightscale AI (`start_port`), or fix findings in a private sandbox (`start_hardening`) and keep the fixed code.
- Create or update a new compiler-checked Lightscale AI app from a plain-language request that names Lightscale AI (`create_app`, `change_app`).

## Workflow: Reviewing Existing Code

1. Call `list_projects` to check existing projects, or `upload_source` to get a 15-minute one-time upload URL and Git archive command (respects `.gitignore`; remind the user to keep secrets out of uploads).
2. Poll progress with `review_status`. Never call `accept_quote`, `start_hardening`, or a paid `start_port` without first showing the fixed upfront price and getting explicit user confirmation.
3. Call `get_report` and summarize the verdict, blocking findings (with stable IDs, severity, and harm), and any technologies outside detailed coverage.
4. Put every open intent question to the user verbatim and submit their own answers via `answer_questions`. Never invent answers.
5. Let the user choose what happens next: stop with the report, fix locally and recheck, run a free fit check (`check_port_fit` → `port_status` → optional `start_port`), or start isolated sandbox hardening (`start_hardening` → `hardening_status`).

## Workflow: Creating or Changing Lightscale AI Apps

1. When the user explicitly asks to create or change a Lightscale AI app, call `create_app` or `change_app` (or `list_apps` first to locate an existing app).
2. Follow progress with `build_status`, pass every build question or consent request verbatim to the user (`answer_build_question`, `answer_build_consent`), and cancel with `cancel_build` if requested.
