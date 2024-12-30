# Location

_Inherits from [Notifier](../Notifier.md)_

Abstract object to be used to define locations

## Variables

| Name      | Type          | Description                                                                                         |
|-----------|---------------|-----------------------------------------------------------------------------------------------------|
| `player`  | [](Player.md) | The Player object.                                                                                  |
| `actions` | List          | A list containing a list of [Actions](Action.md). Each outer list corresponds to a different stage. |
| `stage`   | Integer       | Current stage number                                                                                |


## Functions
| Name             | Description                    |
|------------------|--------------------------------|
| set_stage(stage) | Sets the stage of the Location |


***


# Home

_Inherits from [Location](https://github.com/j-xsen/monotony/wiki/Location)_

The starting Location.

## Actions

### Stage One
- WakeUp ([](Action.md))

### Stage Two
- GoToWork ([](Action.md))
- Eat ([](DelayAction.md))
- Bathe ([](DelayAction.md))


***


# Work

_Inherits from [Location](https://github.com/j-xsen/monotony/wiki/Location)_

Where the work mini-game takes place.

## Actions

### Stage One
[none]
