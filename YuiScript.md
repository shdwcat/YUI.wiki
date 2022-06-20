**YuiScript** is a mini scripting language embedded in YUI, which enables you to create advanced [[data binding]] and [template](templates) behavior. At a basic level it's very similar to the GML you use in the rest of GameMaker, with some small differences either for convenience or due to limitations.

### Using YuiScript In a `.yui` File
When you want to use YuiScript to define a value in a .yui file, you need to use an expression that begins with one of the three **signifier** characters, `@` `$` and `&`, that tell YUI to treat the value as a YuiScript expression, **or** use the `@@` escape syntax to use an expression that doesn't start with one of the signifier characters. For example:

```yaml
type: button
content: @label // data binding
border_color: $button_border_color // slot value
background: &menu_button_background // resource value
tooltip: @@ 'Tip: ' + @tip_text // escape syntax
```

Most of the time you will naturally use one of the signifier characters at the start of an expression, but there are a few cases (such as event handlers) where you will need to use the `@@` escape syntax.

# Syntax
[Keywords](#Keywords)<br/>
[Identifiers](#Identifiers)<br/>
[Supported Operators](#Supported-Operators)<br/>
[Calling Functions](#Calling-Functions)<br/>
[Handling Events](#Handling-Events)<br/>
[Assigning Values](#Assigning-Values)

## Keywords
YUI supports the following keywords:
|Keyword(s)|Description|
|----------|-----------|
|`equals`|equivalent to `==` operator|
|`not`|equivalent to `!` prefix operator|
|`and` `or`|use instead of `&&` and <code>&#124;&#124;</code> (which are not supported)|
|`then` `else`|use instead of `?:` operator (which is not currently supported)|
|`true` `false` `undefined`|equivalent to the same in GML|

## Identifiers
Identifiers are how you refer to values that exist elsewhere: in game data (`@`), slot values (`$`), and resources (`&`).

### `@` Data Binding
The `@` character lets you bind to data on the current [Data Context](https://github.com/shdwcat/YUI/wiki/Data-Binding#so-whats-the-data-context-exactly). For example, if the current data context is your player object, you might use `@health` to bind to the `health` variable on the player object.

You can use `.` and `[]` to access struct values or array indexes, for example:
* `@inventory.weapons` would refer to the `weapons` variable on the `inventory` struct of the data context
* `@inventory.weapons[0]` would refer to the first item in the `weapons` array on the `inventory` struct

You can even use *other* identifiers with `[]`:
* `@inventory.weapons[@selected_weapon_index]` would resolve `@selected_weapon_index` to its value, and then use that value to access the `weapons` array

You can also use `[]` to access struct variables dynamically:
* `@inventory[@category]` would resolve `@category` to a value, and then access the variable with that name on the `inventory` struct.
  * **Note**: Unlike GML which requires you to use the `[$]` accessor to access struct variables dynamically, YuiScript can automatically detect whether a value is a struct or array and use the correct accessor for you.

Finally, you can use `@` on its own to refer to the current data context itself:
* `text: @` would set the `text` value to the current data context (as a string)

### `$` Slot Values

The `$` character lets you access slot values in the definition of a [Template](Templates). A Slot is essentially a custom property defined by the template, and the `$` syntax let's you *use* that slot value within the definition.

Here's the very simple definition of the built-in [[meter_bar]] widget:
```yaml
  meter_bar:
    type: template
    slots:
      min: 0
      max: 100
      value: 0
      meter_sprite: yui_white_pixel // default to a white pixel
      meter_blend_color: null
    template:
      type: border
      content:
        type: image
        sprite: $meter_sprite
        blend_color: $meter_blend_color
        size:
          w: $value / ($max - $min),
          w_type: proportional
          h: stretch
```
Here you can see how `$value` and so on are used to access the slot values for the slots defined in the `slots` section.

You can use `.` and `[]` with slot values in the same way as with [`@` data bindings](#-data-binding).

### `&` Resource Values

The `&` character lets you access resource values for the current screen. For example, you might want to access a resource when setting an [elememt](elements) theme value in a [theme](themes) file:

```yaml
// declare theme resources
resources:
  control_bg: #252525
  control_border: #1b1b1b
```
```yaml
// theme example (partial)
button:
  background: &control_bg
  border_color: &control_border
  ...

text_input:
  background: &control_bg
  border_color: &control_border
  ...
```
Resources are a simple and powerful way to declare values or data in one place and refer to it in many other places.

You can use `.` and `[]` with resource values in the same way as with [`@` data bindings](#-data-binding).

## Supported Operators
YUI Supports the following operators (from tightest precedence to loosest)

|Prec|Operator|Description|Associates|
|----|--------|-----------|----------|
|`()``[]``.`|
|``|||||
|``|||||
|``|||||
|``|||||
|``|||||
|``|||||
|``|||||

## Calling Functions
TODO

## Handling Events
TODO

## Assigning Values
TODO