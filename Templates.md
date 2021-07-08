A Template is a [Resource](Resources) you can define in order to create a re-usable chunk of UI with custom properties called 'slots'. Let's look at a simple example:

<pre>
resources:
  play_pause_button:
    type: template

    slots:
      is_paused: false
      toggle_is_paused: null

    template:
      type: button
      padding: 5
      content:
        type: image
        sprite: { $slot: is_paused, equals: true, then: spr_play_icon, else: spr_pause_icon }
      on_click: 
        handler: { $slot: toggle_is_paused }
        parameters: { $slot: is_paused }
</pre>

Here we're defining a new template with the ID: `play_pause_button`.

The `slots` section then defines the custom properties we want to add and their default values. The default values can even be bindings!

The `template` section then defines the YUI element to use elsewhere, except that now in addition to the normal [[data binding]] options, we can also use `$slot`, and the value for `$slot` is the name of the incoming slot value to use for that binding. Note that you can use `$slot` within a binding in a *nested* element, such as in the example above when defining the `sprite` value for the `image` element used in the button's `content` property.

So where do those incoming slot values come from? Let's take a look at how we use a template:

<pre>
type: panel
layout: horizontal
spacing: 10
elements:
  - "Play/Pause"
  - type: play_pause_button
    is_paused: { path: is_music_paused }
    toggle_is_paused: play_or_pause_music
</pre>

Wow, that looks like just like a built in [element](Elements)! The slots we defined in the template definition get set just like regular properties of a built in element.

You can even override the properties of the root element of the template. In the above example definition, the `padding` property of the button in the template is set to 5, but we could stomp that with a new value when using the template:

    type: play_pause_button
    padding: 10
    is_paused: { path: is_music_paused }
    toggle_is_paused: scr_play_or_pause_music

This also works for properties that aren't explicitly defined in the template definition. For example, you could set the `border_color` property, even though that isn't explicitly set in the template definition. Basically, any properties that don't match one of the `slots` will get forwarded to the root element of the template. NOTE: If that property doesn't exist on the root element, it will get ignored!

That's really all there is to templates: define your `slots`, then use `$slot` in the template's content to refer to those slot values. Very simple, but incredibly powerful when put to good use.