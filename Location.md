# Location

_Inherits from [](Notifier.md)_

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
