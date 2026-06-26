# Log
_Inherits from [](DetailRectanglePane.md)_

The Log pane

## Variables
| Name  | Type | Description                        |
|-------|------|------------------------------------|
| items | List | List of [Log Entries](LogEntry.md) |

## Functions
| Name       | Description                     |
|------------|---------------------------------|
| add(entry) | Adds [](LogEntry.md) to `items` |

***

# LogEntry

Entry for [](Log.md)

## Variables
| Name  | Type        | Description        |
|-------|-------------|--------------------|
| label | DirectLabel | Entry label object |

## Functions
| Name              | Description                       |
|-------------------|-----------------------------------|
| move_down         | Moves down the entry by one space |
| reparentTo(frame) | Reparents `label` to `frame`      |