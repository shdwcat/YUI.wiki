A Fragment is a [Resource](Resources) whose content is just an [Element](Elements) that you'd like to re-use in multiple places. For example, here's the [`main_panel`](https://github.com/shdwcat/YUI/blob/main/datafiles/YUI/Templates/main_panel.yui) fragment from the Example Project:
<pre>
resources:
  main_panel:
    type: fragment
    content:
      type: panel
      bg_sprite: yui_panel_bg
      padding: 10
</pre>
This is a really simple fragment, with just a single element with some if its properties set, that we'd like to re-use simply to save us the effort of typing out those properties every time we want a panel with a background and the desired padding. It also means that if we decided to change what our `main_panel` should look like, we can change that in this one place rather than having to go hunt down each time we'd made a panel with these properties.

Note that the fragment doesn't have `elements` or even `path`+`template` even though those are required for a panel -- that's because, as with [[Templates]], when you use a fragment you can override any of its properties. Here's where the `main_panel` is used in the [`welcome_screen`](https://github.com/shdwcat/YUI/blob/main/datafiles/YUI/Screens/welcome_screen.yui) from the Example Project:

    - type: main_panel # this is an example of a YUI fragment,
                       # check out the main_panel.yui file referenced above
      canvas: # when the parent panel's layout is set to 'canvas',
              # you can set canvas properties on the child elements
              # also supports: bottom, right, center: true, center: h, center: v
        top: 50
        left: 50
      padding: 20
      spacing: 10 # spacing controls the distance between child elements of a panel      
      elements:
        ...

As with [[Templates]], using a fragment is as simple as setting the `type` property to the name of the fragment resource. In this case, we've even overridden the `padding` property to be a bit bigger, and added all the other necessary properties to the panel for the use case.

### What's the difference between a Fragment and a Template?
The important difference between a fragment and a template is that a fragment has no performance cost. When YUI loads up the screen, the fragment content is inserted in place wherever the fragment is used, so it behaves just as if the element had been there the whole time. In contrast, a template has some performance cost due to managing the `slots` variables.