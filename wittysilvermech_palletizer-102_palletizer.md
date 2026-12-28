# Model wittysilvermech:palletizer-102:palletizer

Packs boxes from the pick-station onto the pallet in a configurable pattern.

## Configuration

The following attribute template can be used to configure this model:



### Attributes

The following attributes are available for this model:

| Name | Type | Inclusion | Description |
|---|---|---|---|
| `columns` | int | Required | Boxes across the pallet, at least 1 |
| `rows` | int | Required | Boxes along the pallet, at least 1 |
| `layers` | int | Required | Layers to stack, at least 1 |
| `box_height_mm` | float | Required | Box height, above zero |

### Example Configuration



## DoCommand

This model is driven through `DoCommand`. Every command names its verb with the `command` key.

| Verb | Does | Answers |
|---|---|---|
| `status` | Reports the resources it resolved | `{"resources": {...}, "boxes_packed": <int>}` |
| `clear` | Empties the pallet, the scene, and the record | `{"cleared": true}` |
| `pick` | Picks the next box off the pick-station | `{"picked": true}` |
| `place` | Places the held box in the next slot | `{"slot": <int>}` |
| `pack` | Packs the whole pattern, from empty | `{"placed": <int>}` |

An unrecognized verb answers `{"error": "unknown command: <verb>"}`.
