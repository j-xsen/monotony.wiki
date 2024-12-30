# DetailRectangle

_Inherits from [](Panel.md)_

## Variables
| Name      | Type             | Description               |
|-----------|------------------|---------------------------|
| player    | [](Player.md)    | Player object             |
| nav_log   | DirectButton     | Button to go to Log       |
| nav_inv   | DirectButton     | Button to go to Inventory |
| log       | [](Log.md)       | Log frame                 |
| inventory | [](Inventory.md) | Inventory frame           |

## Functions
| Name                   | Description                                    |
|------------------------|------------------------------------------------|
| goto_inventory         | Goes to the inventory tab                      |
| goto_log               | Goes to the log tab                            |
| switch_inv_log(is_inv) | Sets the navigation buttons based off `is_inv` |
