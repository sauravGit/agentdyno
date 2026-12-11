# Security Policy

## Reporting a vulnerability

Do not open a public issue for a security bug. Report it privately through
GitHub's private vulnerability reporting: the repository's **Security** tab →
**Report a vulnerability**.

Include what you found, how to reproduce it, and what you think the impact
is. A fix will be developed privately and disclosed with the release that
contains it.

## Scope notes

AgentDyno runs local model servers and, in LAN mode, exposes a bearer-token
gated control-plane API on the local network. The raw inference port stays
loopback-only. Reports about the local server, the proxy, the dashboard, or
the LAN control plane are in scope.
