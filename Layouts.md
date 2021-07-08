Layouts are what determines how a [`panel`](panel) positions its child elements within the available space. Some layouts have additional properties that modify how they behave.

These are the available layouts:

- [`vertical`](vertical)<br/>
  This is the default layout and will simply arrange elements vertically from top to bottom.

- [`horizontal`](horizontal)<br/>
  This layout will arrange elements horizontally from left to right.

- [`grid`](grid)<br/>
  With this layout you can specify a number of rows and columns and the elements will be positioned aligned to the grid, starting horizontally left-to-right and then wrapping to the next grid row as needed.

- [`canvas`](canvas)<br/>
  Canvas allows you to position elements relative to the edges of the panel space, for example you could position an element 50 pixels from the bottom edge and 10 pixels from the right edge. This layout is great for creating a HUD type UI.

- [`overlay`](overlay)<br/>
  This layout will stack elements right on top of each other, with the first element being at the bottom of the stack. This can be useful if you want to stack some content on top of a background image or two.
