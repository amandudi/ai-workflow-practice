---
name: update-github-info
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
engine:
  id: copilot
  copilot-sdk: true
permissions:
  contents: read
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Update `site/content/github-info.md` based on the latest GitHub Blog information.

1. Read `notes/mona-notes.md` for Mona's editorial guidance.
2. Fetch https://github.blog/latest/ and https://github.blog/changelog/ using web-fetch.
3. Update `site/content/github-info.md` with concise, practical, source-backed developer guidance. Preserve the file's useful existing structure unless a substantive update is warranted.
4. Only edit `site/content/github-info.md`.
5. Use the create-pull-request safe output to propose the changes. Do not write directly to `main`.
6. Open a pull request for Mona to review. Put `For Mona to review` in the pull request title or body. If Mona's GitHub reviewer login is available in repository context, request Mona as a reviewer; otherwise do not guess a login.
