# Gamble Prices by Character Level

Gold gambling (Faustus and the other gamble vendors) is priced by your current character's level.

The base game raises a low-level character's gamble prices to at least the price at
min(your highest character's level in that league − 20, 68). This mod removes that floor.

A server script mod (no core patch, no client half). It reprices the gamble window's core offers through
`GameEvents.Gambles`. Offers added by other mods keep their prices.

## Install

`.\build.ps1`, then Waypoint → Install from folder → `out\gamblecharacterlevel`.

## License

Public domain, under the [Unlicense](LICENSE).
