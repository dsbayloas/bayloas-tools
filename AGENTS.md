# Bayloas Free Tools - agent guide

**tools.bayloas.com**: free calculators/tools for owner-operators and small fleets (Cloudflare Pages). Separate from bayloas.com (WordPress, untouched). Same design style as driver/go.

## How to work with Talha (owner, Bayloas)
- Replies: short, plain, human English. No em dashes. Say what changed and what he must do next.
- Do only what was asked. Don't touch unrelated features; if the request is unclear, ask 1-3 short questions first.
- Never ask for passwords or API keys in chat. Never commit lockfiles (`package-lock.json`, `bun.lock`, `yarn.lock`, `pnpm-lock.yaml`).
- Check before you ship: type check / build (`npx tsc --noEmit -p .`, `npm run build`) and, for UI, a quick Playwright screenshot with mocked APIs.
- Ship: commit on the session branch, open a PR with `gh api repos/dsbayloas/<repo>/pulls`, squash-merge it (`.../merge` with `sha`), then `git merge -s ours origin/main -m "Sync with main (no code change)"` and push the branch. Merging to `main` deploys (Cloudflare). On "Base branch was modified" re-fetch and retry.
- **Names must say what the update is for.** PR title and commit title = the specific change and who it helps, e.g. "Call recordings: In office / Online tabs for lead agents". Never generic ("update", "fix", "changes", branch names). PR body = 2-4 lines: what was wrong or asked, what changed, who sees it. Merge with `-f commit_title='<PR title> (#<n>)' -f commit_message='<one line: what and why>'` so the Cloudflare deploy history reads the same.
- Money: prefer free (Cloudflare free plan, free AIs first, free WhatsApp messages). Point out any cost before adding it.
