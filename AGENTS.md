# AGENTS.md

## Publishing

Never publish to npm without the user's explicit approval. Publishes go through
npm's staged publishes: stage with `npm stage publish` (never `npm publish`), then the user
approves it at https://www.npmjs.com/settings/gunchev/staged-packages. Report
which packages and versions were staged and wait for that approval — never
approve a staged publish yourself. This holds even when the task says "release".

