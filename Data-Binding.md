Data Binding is how you get data from your game into the UI. Many of the properties of the various YUI [[Elements]] are *bindable*, and you can see which ones are bindable in the documentation page for each element. What does it mean to be bindable? Consider the following text element:

    type: text
    text: "100" # we want this to be the player health!

Wouldn't it be nice if we could replace the `100` with the actual health of our player object? Well, you can do that really easily:

    type: text
    text: { path: health } # that's more like it

By switching `text` to a struct with a `path` property instead of a string literal, that tells YUI that the value should instead be bound to the game data. The `path` property tells YUI what variable to read from the current data context. Assuming the current data context is the player object, then this text element will now display the `health` variable of the player.

This on its own is quite useful, but it gets really powerful when used with the [`panel`](panel)'s `path` and `template` properties. For example:

    type: panel
    path: inventory_items
    template:
      type: text
      text: { path: display_name }

So what does this do? Well, the `path` tells the panel to data bind to the `inventory_items` field on our player object, and the `template` property tells it to render each item in the `inventory_items` array using a [`text`](text) element. And *that* text element is set to display the `display_name` variable on each item in that `inventory_items` array.

So ultimately, we're displaying the names of each item in the player's inventory! And that list will update *automatically* whenever you update the `inventory_items` list in your game code. That's pretty cool for 5 lines of YUI! Of course, the `template` doesn't need to be a simple `text` element. You can put any complex YUI element there instead to show as much information about each inventory item as you'd want.

One thing to note here, is that when using the `panel` like this, the data context for the template is changed to be the individual item from the array, to allow you to bind to the fields of that item. Otherwise, the binding would still apply to the top level data context, which would be much less useful.

### So what's the Data Context exactly?

The Data Context acts as the basis for all data bindings in a screen. The data context for a [Screen](Screens) is set up when you place the [`o_yui_screen`](o_yui_screen) object in a room, via the `data_context` variable. You can set it to any GMS game object, or any other GMS struct of your choice. The general idea is that you can set this data context once, when the screen is created. Then, you can update the various variables on the data context object/struct however you'd like according to your game logic, and the UI will *automatically* update to display that information, thanks to the data binding system. Set it and forget it!

As described in the `panel` example above, the data context for a `panel`'s template will automatically change to match the each item. You can also manually change the data context for an element via the `data_source` [shared property](Shared-Properties). This can be useful if your data context has variables which are themselves important structs.

## Data Binding Properties

A data binding can have more properties than just the `path` property, as described below.

#### **`path`**
**Type**: path string<br/>
The `path` defines the variable path relative to the data context. In the above examples we used a single variable name, but `path` also supports `.` notation, so you can also define a path to a value nested under multiple structs:
`{ path: player.equipped_weapon.damage }`

#### **`transform`**
NOTE: this property will likely be renamed soon to avoid confusion
**Type**: transform resource ID *or* transform script asset name<br/>
The `transform` property allows you to perform some transformation logic on the raw value from the game data to the value to be used by the YUI element. It can be either the id of a transform [resource](Resources), or the name of a script asset to run to perform the transformation. See [[Transforms]] for more details.

#### **`fallback`**
**Type**: string/number/boolean<br/>
The `fallback` property allows you to define a value to be used as a fallback if the binding otherwise fails in some way, such as one of the variables in the `path` property not being found on the current data context.

#### **`equals`**
**Type**: string/number/boolean<br/>
The `equals` property allows to perform some quick boolean logic against a bound value without having to write a custom transform in each case. For example, you can control the visibility of an element by checking the value of something that isn't a boolean:

    type: text
    text: Enraged
    visible: { path: character_state, equals: "character_state_enraged" }

In this case, the `character_state` value on the data context could be any string, and the binding will check if that value matches the value specified by `equals` and return a `true` or `false` for the `visible` property of the `text` element.

#### **`is_not`**
**Type**: string/number/boolean<br/>
`is_not` is the opposite of the `equals` property, and will evaluate to `true` when the bound value *is not* equal to the value specified for `is_not`. For example:

    type: text
    text: Player is alive!
    visible: { path: health, is_not: 0 }

#### **`is_none`**
**Type**: string/number/boolean<br/>
`is_none` is similar to `equals` and `is_not` except it checks if a value is `undefined` or `noone`, which are values that are difficult to express correctly in YAML. It will evaluate to true if the bound value evaluates to `undefined` or `noone`. NOTE: in the future, `noone` may be removed as a consideration here.

#### **`then`/`else`**
**Type**: string/number<br/>
`then` and `else` can be used in conjunction with the `equals` `is_not` and `is_none` properties described above, and can be used to easily convert the resulting boolean value into a different string or number. For example, you might want to convert that `true` or `false` into the name of an sprite for use in an [`image`](Image) element:

    type: image
    sprite: { path: health, equals: 0, then: spr_player_dead, else: spr_player_alive }

Altogether these properties allow you to perform a significant amount of logic in data bindings without having to write custom transform code to handle it.