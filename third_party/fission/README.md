# Fission

Connect the [Fission](https://fission.gg) desktop analytics service to your agent. Review release adoption, crash-free sessions, update funnels and retention across Electron, Tauri and Overwolf apps.

## Connect

1. Install this plugin in an MCP client that supports Streamable HTTP and OAuth.
2. Sign in to Fission and choose an organization you own or administer. Confirm the client and return address, then approve read access.
3. Ask the agent to list your apps. Check that they belong to the organization you selected.

## Try a release review

> Compare the past 14 days with the previous 14 for my app. Show sessions, share of sessions and crash-free rates for each build. Highlight small samples and unavailable metrics. Use aggregate results only.

## Access and privacy

The server at `https://app.fission.gg/mcp` reads reports from one authorized organization. It cannot modify subscriptions or delete events. Results can reach your agent's model provider. Keep raw reads off in Fission's privacy settings for routine analysis. Keep tokens and SDK keys out of prompts.

Revoke access in [Fission Integrations](https://app.fission.gg/app/integrations) at any time.

[Connection guide](https://docs.fission.gg/guide/mcp) · [Privacy](https://fission.gg/privacy) · [Support](https://fission.gg/contact)

MIT licensed plugin files. A.C.N. 699 749 570 PTY LTD operates the hosted Fission service.
