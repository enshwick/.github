# Enshwick on GitHub

The organization profile, community files and Renovate preset of
[Enshwick](https://enshwick.com), the modding framework and API for Enshrouded.

## Enshwick is taking a long nap

1.0 is done, and it's the last release for now. Enshwick was built with a lot
of care: a stable ABI, typed APIs generated from the game itself, and mods
that keep working on patch day. Polish and engineering were the whole point.

But right now I don't see enough demand to justify keeping a whole platform
running, so I'm putting it to bed. If you need mods today, check out
[Kiln](https://github.com/frostdev-ops/kiln),
[EMF](https://github.com/matenm/emf-enshrouded) and
[ShroudForge](https://github.com/bonsaibauer/shroudforge): their authors are
actively building them and they move fast. If enough people show up asking
for Enshwick, I'll happily wake it up.

Until then, the code is MIT: take it, fork it, build something cool on it.
The repositories stay open.

| Path | What |
| --- | --- |
| [`profile/`](profile) | the README that [github.com/enshwick](https://github.com/enshwick) shows, and its banner |
| [`CONTRIBUTING.md`](CONTRIBUTING.md), [`SUPPORT.md`](SUPPORT.md), [`SECURITY.md`](SECURITY.md) | the community files of every repository that has none of its own |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE), [`.github/pull_request_template.md`](.github/pull_request_template.md) | the issue forms and the pull request template of every repository that has none of its own |
| [`renovate/default.json`](renovate/default.json) | the Renovate preset every repository extends |

The profile repeats the site's words and shows its card for Enshwick; the
comment at the top of [`profile/README.md`](profile/README.md) names each
source.
