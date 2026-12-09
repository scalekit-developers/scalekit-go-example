<p align="left">
  <a href="https://scalekit.com" target="_blank" rel="noopener noreferrer">
    <picture>
      <img src="https://cdn.scalekit.cloud/v1/scalekit-logo-dark.svg" height="64">
    </picture>
  </a>
  <br/>
</p>
<h1 align="left">
  Go Example App
</h1>

<a href="https://scalekit.com" target="_blank" rel="noopener noreferrer">Scalekit</a> provides auth and actions on behalf of users, with 600+ connectors and 35,000+ tools. This Go example demonstrates how to implement both traditional B2B authentication (SSO, passwordless) and cutting-edge agentic workflows using Scalekit's Go SDK.

<div>
📚 <a target="_blank" href="https://docs.scalekit.com">Documentation</a> - 🚀 <a target="_blank" href="https://docs.scalekit.com">Quick-start Guide</a> - 💻 <a target="_blank" href="https://docs.scalekit.com/apis">API Reference</a>
</div>
<hr />

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/scalekit-go-example.
If the current folder isn't this example in a clone of that repo, run
`git clone --recurse-submodules https://github.com/scalekit-developers/scalekit-go-example.git` and `cd scalekit-go-example`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** the app runs on http://localhost:8080. Signing in sends you to your Scalekit environment's login page; after you sign in (any `@example.com` address reaches the SSO simulator in a development environment), the app shows your profile.

Your agent reads [`AGENTS.md`](AGENTS.md) for the redirect URI, env vars, expected output and gotchas.

## Prerequisites
- Go 1.25 or later.
- A [Scalekit](https://scalekit.com) account and its development environment.

## Run it yourself
1. Clone with `--recurse-submodules` as above. The UI in the `web` submodule is embedded at build time; in an existing clone, run `git submodule update --init`.
2. In the Scalekit dashboard, add `http://localhost:8080/auth/callback` under Authentication → Redirect URLs.
3. Copy the env file and fill in the three `SCALEKIT_` values from Developers → Settings → API Credentials:
   ```sh
   cp .env.example .env
   ```
4. Install and run:
   ```sh
   go mod download
   go run .
   ```
5. Open http://localhost:8080 and sign in.

## API Reference

See the [Scalekit API docs](https://docs.scalekit.com/apis) for more information about the API and authentication.
