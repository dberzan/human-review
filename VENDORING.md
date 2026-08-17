# Vendoring notes — dberzan/human-review

A **patched vendored fork**, not a contribution fork. It exists so the skill installs as a Claude Code
plugin and appears in Settings → Capabilities → Plugins, instead of being written flat by
`human-review setup --global`.

## Frozen at

Upstream `petergyang/human-review` @ `dbcb7a69fa4739c4245ee178468f2bc2d6fb2991` (v0.6.1) — the commit
vetted on 2026-08-16. Upstream HEAD was still at this exact commit when the fork was taken.

## Patches applied on top of the vetted commit

1. `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` — **added**. Upstream ships no
   Claude manifest.
2. `skills/human-review/SKILL.md` — **added**, a copy of `src/SKILL.md` with **all five
   `npx -y human-review` calls rewritten to `human-review`**.

That second patch is the whole reason this fork is patched rather than clean, and it carries the one
real finding from the vet. `npx -y human-review` does not mean "the version that was reviewed" — it
means "fetch whatever npm publishes at this moment, then run it". Worse, measured at install time:
**npm publishes only 0.3.0 while this reviewed tree is 0.6.1**, so every unpinned call was already
resolving to code three minor versions behind anything that was ever examined.

Upstream itself avoids this at *generation* time — `src/setup.js`'s `skillFor()` does
`readSkill().replaceAll("npx -y human-review", cmd)`, substituting a durable binary when one is on
PATH. A plugin ships its `SKILL.md` verbatim with no generation step, so shipping `src/SKILL.md`
unmodified would have reintroduced the exact finding that installing pinned had just closed. The
patch performs upstream's own substitution ahead of time, permanently.

## The CLI is installed separately, and must stay pinned

This plugin carries **instructions only**. The `human-review` binary is installed globally from the
same vetted commit:

    npm install -g "github:petergyang/human-review#dbcb7a69fa4739c4245ee178468f2bc2d6fb2991"

A plain `npm install -g human-review` would silently fetch the unreviewed 0.3.0 and undo this.

## Do not re-run `setup --global`

`human-review setup --global` writes a flat skill into `~/.claude/skills/human-review/` (plus
`~/.codex` and `~/.agents`). That flat copy was deleted when this plugin was installed. Re-running
setup recreates it, and two skills of the same name then collide. There is no guard against this — it
is a documented "don't", not an enforced one.

## Taking an upstream update

Never fast-forward. Re-vet the new commit through `security:install-guard`, re-check what npm actually
publishes at that moment, replay both patches, reinstall the CLI from the new commit, then bump
`pinned_sha` in `~/.claude/security/vendored-forks.json`.
