Satchel is a reskin of the default BackpackGui located in [CoreGui](https://create.roblox.com/docs/reference/engine/classes/CoreGui). Satchel acts very similar to the default backpack and is based on a fork on the default backpack. Behaviors between the two should remain the same with both of them managing the [Backpack](https://create.roblox.com/docs/reference/engine/classes/Backpack).

## Summary

### Attributes

| Attribute | Description | Default |
| :--- | :--- | :--- |
| BackgroundColor3: [`Color3`](https://create.roblox.com/docs/reference/engine/datatypes/Color3) | Determines the background color of the default inventory window and slots. | `[25, 27, 29]` |
| BackgroundTransparency: [`number`](https://create.roblox.com/docs/scripting/luau/numbers) | Determines the background transparency of the default inventory window and slots. | 0.3 |
| CornerRadius: [`UDim`](https://create.roblox.com/docs/reference/engine/datatypes/UDim) | Determines the radius, in pixels, of the default inventory window and slots. | `0, 8` |
| EquipBorderColor3: [`Color3`](https://create.roblox.com/docs/reference/engine/datatypes/Color3) | Determines the color of the equip border when a slot is equipped. | `[255, 255, 255]` |
| EquipBorderSizePixel: [`number`](https://create.roblox.com/docs/scripting/luau/numbers) | Determines the pixel width of the equip border when a slot is equipped. | `5` |
| InsetIconPadding: [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans) | Determines whether or not the tool icon is padded in the default inventory window and slots. | True |
| OutlineEquipBorder: [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans) | Determines whether or not the equip border is outline or inset when a slot is equipped. | True |
| TextColor3: [`Color3`](https://create.roblox.com/docs/reference/engine/datatypes/Color3) | Determines the color of the text in default inventory window and slots. | `[255, 255, 255]` |
| TextSize: [`number`](https://create.roblox.com/docs/scripting/luau/numbers) | Determines the size of the text in the default inventory window and slots. | `14` |
| TextStrokeColor3: [`Color3`](https://create.roblox.com/docs/reference/engine/datatypes/Color3) | Determines the color of the text stroke of text in default inventory window and slots. | `[0, 0, 0]` |
| TextStrokeTransparency: [`number`](https://create.roblox.com/docs/scripting/luau/numbers) | Determines the transparency of the text stroke of text in default chat window and slots. | 0.5 |

### Methods

| IsOpened(): [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans) |
| :--- |
| Returns whether the inventory is opened or not. |

| SetBackpackEnabled(enabled: boolean): `void` |
| :--- |
| Sets whether the backpack gui is enabled or disabled. |

| GetBackpackEnabled(): [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans) |
| :--- |
| Returns whether the backpack gui is enabled or disabled. |

| GetStateChangedEvent(): [`RBXScriptSignal`](https://create.roblox.com/docs/reference/engine/datatypes/RBXScriptSignal) |
| :--- |
| Returns a signal that fires when the inventory is opened or closed. |

## Attributes

### BackgroundColor3

Determines the background color of the default inventory window and slots.

### BackgroundTransparency

Determines the background transparency of the default inventory window and slots.

### CornerRadius

Determines the radius, in pixels, of the default inventory window and slots.

### EquipBorderColor3

Determines the color of the equip border when a slot is equipped. 

### EquipBorderSizePixel

Determines the pixel width of the equip border when a slot is equipped.

### InsetIconPadding

Determines whether or not the tool icon is padded in the default inventory window and slots.

### OutlineEquipBorder

Determines whether or not the equip border is outline or inset when a slot is equipped.

### TextColor3

Determines the color of the text in default inventory window and slots.

### TextSize

Determines the size of the text in the default inventory window and slots.

### TextStrokeColor3

Determines the color of the text stroke of text in default inventory window and slots. 

### TextStrokeTransparency

Determines the transparency of the text stroke of text in default chat window and slots.

## Methods

### IsOpened

Returns whether the inventory is opened or not.

#### Returns

```
boolean
```

### SetBackpackEnabled

Sets whether the backpack gui is enabled or disabled.

#### Parameters

```
enabled: boolean
```

#### Returns

```
void
```

### GetBackpackEnabled

Returns whether the backpack gui is enabled or disabled.

#### Returns

```
boolean
```

### GetStateChangedEvent

Returns a signal that fires when the inventory is opened or closed.

#### Returns

```
RBXScriptSignal
```