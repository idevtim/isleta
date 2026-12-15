# Isleta for Codex

Read [CLAUDE.md](CLAUDE.md) before working in this repository. Its project instructions
apply to Codex too. Follow the reading list for the area you are changing. If a private
record is unavailable, use the published documentation and flag any missing evidence.

## Local permissions

Use the normal workspace sandbox for edits, Git inspection, Swift and Xcode builds,
`./Tools/check.sh`, package tests and app self-tests. Use GitHub's read commands for
issues and pull requests. Follow the release instructions only when asked to publish.
Leave all Git pushes to the owner.

Do not read `.env`, `.env.*`, `*.p12` or `AuthKey_*.p8` files. Exclude them from
searches and command output. Do not run `rm -rf`, `tccutil reset`, `security
find-generic-password`, `security export` or `csrutil`.
