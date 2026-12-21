<p align="center">
  <a href="https://enshwick.com"><img src="https://enshwick.com/og/github/enshwick.png" alt="Enshwick, the modding framework and API for Enshrouded" width="360"></a>
</p>

<!--
Every fact here is on enshwick.com; the words come from src/data/texts.json,
src/data/links.json and the pages of enshwick/docs. Change them there first.
The banner is drawn by that site's build.
-->

**Enshwick is the modding framework and API for
[Enshrouded](https://enshrouded.com).** Its mod loader runs Enshrouded mods on
your PC, on a dedicated server and in a game you host.

- **Rust, Luau, C, C++, Zig** or any language that can include a
  [C header](https://enshwick.com/dev/mods-in-c/), or data alone.
- **After a game update**, Enshwick turns off only what it cannot find and
  names it in chat.
- **On servers too**: players install the same mods, except those that run
  only on the server.
- **Free mods by the team**: Admin Tools, Better Altars, Game Rates and more,
  under the MIT licence.

**[enshwick.com](https://enshwick.com)** ·
[Download][download] ·
[Players' guide](https://enshwick.com/start/first-modded-game/) ·
[Mod makers' docs](https://enshwick.com/dev/) ·
[Mods](https://enshwick.com/#mods)

**Enshwick is taking a long nap**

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

Not made by or affiliated with Keen Games. Enshrouded is their trademark.

[download]: https://github.com/enshwick/enshwick/releases
