![B.O.B. — Building on a Budget](assets/bob-wordmark.webp)

# B.O.B. Template Library

**B.O.B. — Building on a Budget | Powered by Self-Defi**

Eight software starters for Agentic Income workshops, experiments, and commercial implementation planning.

## Access the private templates

The catalog is public. The eight template repositories require a GitHub account with repository access. GitHub can show a **404** if you open a template while signed out or under a different account.

[Sign in to GitHub and return to this catalog](https://github.com/login?return_to=%2FSelf-Defi%2FBOB-Sandbox%2Fblob%2Fmain%2FTEMPLATE-LIBRARY.md). If you opened this catalog inside another app on your phone, open it in Safari or your usual browser and sign in as **Self-Defi** or another account with access. Then open a template below. Public release requires Self-Defi approval.

| Template | Business use | Difficulty | Agentic Income application |
| --- | --- | --- | --- |
| [AI Voice Receptionist](https://github.com/Self-Defi/BOB-Voice-Agent-Template) | Unanswered calls leave service businesses without a callback record. | Intermediate | Configure a callback and FAQ flow for home services, dispatch teams or service desks. |
| [Standard CRM](https://github.com/Self-Defi/BOB-CRM-Template) | Scattered customer details and notes make it easy to miss follow-through. | Beginner | Set up a customer history and task system for a small contractor or professional service business. |
| [Lead Management System](https://github.com/Self-Defi/BOB-AOS-Template) | Incoming prospects stall when qualification and next actions are unclear. | Beginner | Build a quote-to-conversion pipeline for service businesses or intake teams. |
| [Warehouse Management System](https://github.com/Self-Defi/BOB-WMS-Template) | A warehouse loses time when staff cannot see what arrived, where it is or what shipped. | Beginner | Set up a lightweight intake and fulfillment system for a warehouse or storage room. |
| [Community & Operations Agent](https://github.com/Self-Defi/BOB-Community-Agent-Template) | Community operators need a private view of discussion and issue activity before responding. | Intermediate | Package private operations monitoring for GitHub-based learning or support communities. |
| [Event Registration](https://github.com/Self-Defi/BOB-Registration-Template) | Manage event seats and reminders without duplicate signups or public access to participant records. | Intermediate | Package registration for workshops, demonstrations or scheduled community events. |
| [Outbound Communication](https://github.com/Self-Defi/BOB-Outbound-Template) | Outbound sequences need repeatable approval, delivery tracking and reliable opt-out enforcement. | Intermediate | Configure reviewed, opt-in email follow-up for a small business. |
| [Member Onboarding](https://github.com/Self-Defi/BOB-Onboarding-Template) | Give new members a consistent, resumable path from sign-in through orientation and completion. | Intermediate | Adapt an eight-stage onboarding flow for clients, employees, associations or training cohorts. |

## Tools and costs

The seven Python starters use Git, Python 3.12+ with its standard-library SQLite module, and a browser. Member Onboarding uses Node.js 24, npm, Git and a browser. Local use with synthetic data costs $0 in provider fees. An optional private low-traffic host has an estimated compute budget of $4–10/month before backups, operations and domains. [Hosting reference](https://www.digitalocean.com/pricing).

| Template | Optional integration and cost considerations |
| --- | --- |
| Voice | A live implementation needs a LiveKit project or self-host, OpenAI and a SIP provider. As a usage example, 100 minutes at the listed $0.0676/min LiveKit GPT Realtime inference rate is $6.76 before SIP charges and hosting. [LiveKit pricing](https://livekit.com/pricing). |
| CRM and AOS | A single-operator local setup uses the included database. Cloud hosting and per-user identity are separate deployment decisions. |
| WMS | A keyboard-wedge scanner can provide item and rack input. Hardware and label costs depend on the deployment. |
| Community | Zero inference spend in Observe. Future GitHub ingestion would use a dedicated App and approved HTTPS ingress. |
| Registration | The demo has local bot checks and a mock email outbox. Future live mail could use Resend’s free transactional tier, with volume and daily limits, plus provider bot checks and admin identity. [Resend pricing](https://resend.com/pricing). |
| Outbound | Mock outreach has no mail provider expense. A separately approved live setup needs a sender domain, provider, unsubscribe endpoint and delivery/reply tracking. |
| Member Onboarding | The fictional local demo uses simulated identity and email at $0. A hosted deployment uses Cloudflare Workers, D1, Turnstile and Access, GitHub OAuth and Resend. Small deployments can use existing free allowances where available. The live B.O.B. implementation is at [onboarding.self-defi.com](https://onboarding.self-defi.com/). |

## Start with a template

1. Follow the sign-in link above, then open a template you have access to.
2. Select **Use this template** → **Create a new repository**. Choose the owner, name and visibility, then clone your copy. Review its license and branding terms before reusing or distributing it. [GitHub instructions](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).
3. For a Python starter, create a virtual environment, run the tests and start the demo.

```sh
python3 -m venv .venv
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python app.py --demo
```

4. Open `http://127.0.0.1:8080` and use the temporary operator key from the terminal. Each repository's quick start includes Windows instructions and a synthetic workflow.

For the Node.js Member Onboarding template, run `npm ci`, `npm run check`, then `npm run dev`. Open `http://localhost:8787` for the fictional Juniper Skills Collective workflow. [Onboarding quick start](https://github.com/Self-Defi/BOB-Onboarding-Template/blob/main/QUICKSTART.md).

Share test results and fictional examples in [GitHub Discussions](https://github.com/Self-Defi/BOB-Sandbox/discussions). Follow the [community and privacy guidelines](COMMUNITY_GUIDELINES.md).
