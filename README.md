# Catch up on Microsoft Teams

Find the latest messages in your personal Teams chats, pull out decisions and draft replies with your agent. The agent can work with the same Chromium window you use to sign in.

## Quickstart

With Docker Sandboxes and Display support, start a shared browser from your terminal.

```sh
sbx run codex --name teams-personal --display \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 \
  --kit-arg automation=agent \
  --kit docker.io/olegselajev241/sbx-microsoft-signin:0.1.0 \
  --kit docker.io/olegselajev241/sbx-teams:0.1.0
```

Open https://teams.live.com/ in sandbox Chromium and sign in yourself. Try this in the terminal.

> What changed in my recent Teams chats? List decisions and follow-ups with the sender and time. Keep any draft replies here.

Opening a conversation can mark it read. Use a session you trust the agent and kits to access. The [Teams manifest](teams/teams.yaml) lists the network destinations. See the [marketplace](https://shelajev.github.io/sbx-browser-kits/marketplace.html) for manual and detachable browsing.

## Testing with a team

Keep this checkout next to [microsoft-signin-sbx-kit](https://github.com/shelajev/microsoft-signin-sbx-kit). Personal Teams was tested with Advanced browsing. To help test work or school accounts, see the [test guide](TESTING.md). Please [report issues](https://github.com/shelajev/teams-sbx-kit/issues) with the account type and error code. Omit private messages, sign-in links and credentials.
