A `panel` is a container for one or more child elements, and controls how the children are laid out within the panel's available space. Children can be defined in the YUI screen file via the `elements` property, or created at runtime from game data using the `path` and `template` properties.

## Using `elements`
TODO

## Using `path` and `template`
TODO

## Required Properties
`elements`<br/>
*or*<br/>
 `path` and `template`

## Core Properties

|Property|Type|Default Value?|Bindable?|Description|
|--------|----|--------------|---------|-----------|
|`layout`|[`vertical`](layouts/vertical), [`horizontal`](layouts/horizontal), [`grid`](layouts/grid), [`canvas`](layouts/canvas), or [`overlay`](layouts/overlay)|[`vertical`](layouts/vertical)|no|The `layout` property controls how child elements are positioned within the panel's space. The default is vertical, which will stack elements vertically from top to bottom, and use up only as much space as those elements take up. See [[Layouts]] for more information.|
|`elements`|An array of YUI elements|-|no|The `elements` property allows you to define an explicit array of child elements directly in the YUI file.|
|`path`|[[Data Binding]] to an array|-|yes|The `path` property (in conjunction with the `template` property) lets you populate the child elements of an array from game data.|
|`template`|YUI element|-|no|When using the `path` property to bind to game data, the `template` property allows you to define how that data will be displayed. YUI will render each item in the array from the game data using the YUI element defined by the `template`, and will set the [[data context]] of that element to be the corresponding item from the array. This way you can use bindings in the template value, and those bindings will get their data from the individual item, rather than from the current data context. NOTE: Don't confuse this property with the [[template]] element!)|

## Positioning
|Property|Type|Default Value|Bindable?|Description|
|--------|----|-------------|---------|-----------|
|`alignment`|`default`, `stretch`, `center`, or [[{alignment definition}]]|`default`|no|`alignment` controls how the layout aligns elements within the available space. Only supported by [[vertical]] and [[horizontal]] layout.|
|`padding`|number or [[{padding definition}]]|`0`|no|`padding` allows you to define a 'buffer zone' around the contents of the panel. For example, setting padding to `5` will put 5 pixels worth of space around all sides of the content. Padding can also be specified as `[<left-right>, <top-bottom>]` or `[<left>, <top>, <right>, <bottom>]`|
|`spacing`|number|`0`|no|Similar to `padding`, `spacing` allows you to specify the number of pixels to leave *between* elements. `spacing` only applies to `vertical` and `horizontal` layout (`grid` layout uses `row_spacing` and `column_spacing`).|

## Visuals
|Property|Type|Default Value?|Bindable?|Description|
|--------|----|--------------|---------|-----------|
|`bg_sprite`|sprite asset name|-|no|`bg_sprite` specifies a sprite to draw as the background of the child elements. Using a nine-sliced sprite is recommended.|
|`bg_color`|GMS color name or RGB hex code prefixed by `$` e.g. `$FF0000`|-|no|Rather than setting `bg_sprite`, you can also set `bg_color`, which will simply draw a rectangle of the appropriate color as the background for the child elements.|
|`border_color`|GMS color name or RGB hex code prefixed by `$` e.g. `$FF0000`|-|no|When not using `bg_sprite` you can also set `border_color` to draw an (unfilled) rectangle around the child elements in the specified color.|
|`border_thickness`|real number|`1`|no|Used in conjunction with `bg_color`, `border_thickness` defines the thickness of the border rectangle.|