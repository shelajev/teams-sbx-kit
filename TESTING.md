# Testing Teams

Personal Teams worked with Advanced automation. Codex read the latest message in a self-chat. The guest test completed Google sign-in, MFA and Terms of Use, then Teams received HTTP 401 on the Microsoft token request with error 50012. The cause is unresolved.

For the next test, use an account with known access to a work or school team. Verify the same team invitation link in a regular browser first, then try it in a fresh sandbox. Keep the two checkouts side by side. From the Teams checkout, run the following for Advanced automation.

```sh
sbx env run . advanced.yaml --name teams-work-test
```

If Microsoft redirects to Google, use this combination instead.

```sh
sbx env run . google.yaml advanced.yaml --name teams-guest-test
```

In another terminal, run `sbx exec teams-work-test sbx-chrome show` with the chosen sandbox name. Complete sign-in yourself. Verify the expected organization and channel, then ask Codex to read the latest message from a test conversation approved for sharing. Record the account type, sign-in provider, last successful step, error code and any blocked hosts. Omit private links, cookies and message content.
