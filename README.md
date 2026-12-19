# Try Microsoft Teams in a separate browser

Use a dedicated Chromium profile for Teams and ask Codex to turn a few messages into a list of decisions and follow-ups. This local test covers text conversations. Calls and file sharing are outside its scope.

## Start Teams

You'll need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with Display support and a [Codex login](https://developers.openai.com/codex/auth/). Keep the `teams-sbx-kit` and `microsoft-signin-sbx-kit` checkouts side by side. From the Teams checkout, run this command to create `teams-ms`. If the sandbox already exists, use `sbx run --name teams-ms` instead.

```sh
sbx env run .
```

Codex starts in your terminal and Chromium opens on your desktop. Browser tools are off. Codex can still access files in the sandbox, including the browser profile. Sign in only if you trust the agent and kits with that session.

Open [work or school Teams](https://teams.microsoft.com/) or [personal Teams](https://teams.live.com/) in that window. Choose your account and complete any Authenticator prompt yourself. Keep passwords and verification codes out of Codex chat. If your organization requires a managed device, stop and check with your administrator.

If your Microsoft sign-in page offers Google and you normally use that button, open a second terminal in the Teams checkout and run `sbx env run . google.yaml`. This creates a separate profile in `teams-ms-google`. The overlay pulls the Google sign-in kit from Docker Hub automatically. Open the same Teams address in the new window. To reopen it, run `sbx run --name teams-ms-google`. The kit allows access to Google sign-in pages. Your account determines which sign-in options appear.

## Check a conversation

Open a chat or channel you choose. Check that the recent messages load. Opening a chat may mark messages as read. With browser tools off, you choose which messages to copy into Codex. To try the workflow without sharing real messages, paste this fictional exchange into Codex in the terminal.

> At 09:00 Alex proposed moving the demo to Thursday. At 09:05 Sam confirmed Friday and offered to send the agenda by noon. What did we decide and who owes what? Cite each message by sender and time. Keep the answer in chat.

Look for Friday as the confirmed day and Sam as the owner of the agenda. For a real conversation, share only excerpts your organization allows you to send to your model provider.

## If the page stalls

In a second terminal on your computer, run `sbx policy log teams-ms --type network`. Substitute `teams-ms-google` for the Google test. Note the blocked hostnames and ports for the kit maintainer to review. Keep full URLs, login data and messages private. Leave the policy unchanged. The [Teams manifest](teams/teams.yaml) lists the exact sites this kit adds. Organization sign-in and regional chat services may need additional hosts.
