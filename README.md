# uku's Armor HUD (Horizon Rust port)

A Rust port of [uku's Armor HUD](https://github.com/uku3lig/armor-hud)
(uku3lig, MIT; a fork of BerdinskiyBear's Armor HUD), read upstream at commit
233932b. Ported for the Horizon client by sparticle.

## Status

Phase 1, 1:1: the full config model with upstream defaults, the enum tables,
ArmorHudMod's layout constants, getWidgetRect's geometry and the warning gate
(min value or min percent) with the bob intensity. 9/9 tests, run from the
package. Nothing draws yet: no hook draws the HUD or plays the break sound on
the Horizon client API yet.

Pinned to Horizon f00125f61f794aaa3d4e950d301f353b35b6ee3d and horizon-mixins
e59da9094f0c2fdda6c627fe9eff22dec6a906f0.

## Licence

MIT, carrying upstream's notice (BerdinskiyBear 2021 plus uku3lig); see
LICENSE.
