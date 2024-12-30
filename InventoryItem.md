# InventoryItem

An Item for the [](Inventory.md)

## Variables
| Name    | Type           | Description                                   |
|---------|----------------|-----------------------------------------------|
| message | [](Message.md) | Message object                                |
| button  | DirectButton   | Button that is press-able to open the message |

## Functions
| Name               | Description                              |
|--------------------|------------------------------------------|
| reparentTo(parent) | Reparents `button` to `parent`           |
| click              | Function ran on click; displays message. |