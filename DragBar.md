### Table of Content

* [Overview](https://github.com/kris701/NDX/wiki/DragBar#overview)
* [The dragbar settings](https://github.com/kris701/NDX/wiki/DragBar#the-dragbar-settings)
* [Buttons and title](https://github.com/kris701/NDX/wiki/DragBar#buttons-and-title)
* [Drag style](https://github.com/kris701/NDX/wiki/DragBar#drag-style)

### Overview

The dragbar is the bar thats up in the top of the winforms, this bar have multiple settings, such as color, size, dragstyle, maximize settings and so on.

### The dragbar settings

| Setting                           | Function                                  |
| --------------------------------- |:-----------------------------------------:|
| DragbarBackColor { get, set}      | Gets or sets the color of the dragbar
| DragbarHeight { get, set}         | Gets or sets the height of the dragbar
| DragBarInnerMargin { get, set}    | Gets or sets the inner mari

### Buttons and title

### Drag style

| Dragstyle | Function |
| ---------- |:-----------------------------------------------------:|
| Normal     | Nothing special, just a normal drag animation.
| Opacity    | When you hold the mouse down on the dragbar, the whole forms becomes partially invisible, the degree of invisability can be set with the public variable **DragStyleOpacityFactor**, wich is normally 0.75, which is 75% visable.
