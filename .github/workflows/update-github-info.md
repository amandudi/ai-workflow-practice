---
name: update-github-info
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
engine:
  id: copilot
  copilot-sdk: true
  model: claude-haiku-4.5
model-routing: false
permissions:
  contents: read
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Update `site/content/github-info.md` based on the latest GitHub Blog information and Awesome Copilot workflows.

Sources:
- Mona's editorial guidance: `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/ and https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

1. Read `notes/mona-notes.md` for Mona's editorial guidance.
2. Fetch https://github.blog/latest/ and https://github.blog/changelog/ using web-fetch.
3. Fetch https://awesome-copilot.github.com/workflows/ using web-fetch.
4. Update `site/content/github-info.md` with concise, practical, source-backed developer guidance. Use information from Mona's guidance, the GitHub Blog sources, and the Awesome Copilot workflows source. Preserve the file's useful existing structure unless a substantive update is warranted.
5. Only edit `site/content/github-info.md`.
6. Use the create-pull-request safe output to propose the changes. Do not write directly to `main`.
7. Open a pull request for Mona to review. Put `For Mona to review` in the pull request title or body. If Mona's GitHub reviewer login is available in repository context, request Mona as a reviewer; otherwise do not guess a login.
