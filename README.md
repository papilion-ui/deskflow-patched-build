# Deskflow patched build (unofficial)

Personal build automation only. This repository contains no Deskflow source;
the workflow checks out the official deskflow/deskflow v1.27.0 tag, applies
`patches/combined-v1.27.0.patch` as a single commit (so the built version is
1.27.0.1), and builds the Windows x64 portable ZIP with Deskflow's own CI
dependency and packaging steps.

Patches, all unmerged upstream at build time:

1. Stale mouse button: first commit of deskflow/deskflow PR #10282
   (`isAnyMouseButtonDown` re-checks the real button state).
2. Switch wait timer: timer part of PR #10497 (`Server::isSwitchOkay`
   switches once the switch delay has elapsed even if the event queue has
   not run the timer).
3. Multi-monitor bogus delta guard: PR #10428.

Deskflow is GPL-2.0; see the upstream repository for source and license.
Not affiliated with the Deskflow project.
