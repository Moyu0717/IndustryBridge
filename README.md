# IndustryBridge prototype

Clickable single-page prototype of IndustryBridge, an AI-powered challenge-management LMS for students and organizers.

The app is `index.html`. There is no build step.

The IndustryBridge app for Jira is in `jira-app/` and goes live through the **Jira app (Forge)** workflow.

## Run it

Serve the folder with `python3 -m http.server 8099` and open http://127.0.0.1:8099/.

The shared backend (`supabase/`) is deployed only from `NEOHXY/industrybridge-prototype`. The copy here is not deployed.

## AI (Program plan and poster)

Pages never call an AI provider directly. AI work (program plans, poster style and artwork, Bridge Match agents) runs on the server through the LLM router and the agents (PLAN.md, M22). Until those are live, the organiser studio uses its built-in templates and Bridge Match uses its prepared answers.

Never put an API key in a page or in this repo.
