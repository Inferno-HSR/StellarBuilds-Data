# StellarBuilds character builds

Four character profiles, using Prydwen as the primary recommendation source.
Checked 2026-12-01.

## Profiles
- Firefly (`1310`)
- Acheron (`1308`)
- Aglaea (`1402`)
- Aeon ★ Aha (`1511`)

## DTO compatibility
These JSON files use the updated StatTargetDto fields:
- stat
- target
- minTarget (optional)
- maxTarget (optional)
- condition

The current DTO cannot represent multiple Superimposition variants for one Light Cone, grouped relic-set combinations (such as Scholar 2-piece + flex), or multiple alternative main stats. Those details are retained in notes. The `mainStats` map stores one default option.

## Prydwen sources
- https://www.prydwen.gg/star-rail/characters/firefly
- https://www.prydwen.gg/star-rail/characters/acheron
- https://www.prydwen.gg/star-rail/characters/aglaea
- https://www.prydwen.gg/star-rail/characters/aha

## Important validation note
The profile structure and JSON syntax are validated. Set and Light Cone IDs should be cross-checked against the exact currently installed StarRailRes game-data version before publishing, especially newer Aha entries.
