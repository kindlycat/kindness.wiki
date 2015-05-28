* [Slider widget](#slider-widget)
* [Scroll layout](#scroll-layout)
* [Relative layout](#relative-layout)
* [Animation](#animation)

# Slider widget
#### kindness.widget.slider(fn, args)

**fn**: function, called when value updated. (_default: nil_)

**args**: table of arguments:
* vertical: bool, set the slider to draw vertically. (_default: false_)
* bar_color: color for inactive part of bar. (_default: "#dddddd"_)
* bar_color_active: color for active part of bar. (_default: bar_color_)
* draggable: bool, change value, when move mouse with pressed button. (_default: true_)
* with_pointer: bool, draw pointer. (_default: true_)
* pointer_color: pointer color. (_default: "#dddddd"_)
* bar_line_width: bar width. (_default: 2_)
* pointer_radius: pointer radius. (_default: 5_)

##### :set_value(val, silent)**
* val: int, set value. (0-100)
* silent: bool, don't execute **fn**. (_default: false_)

##### :get_value()**
Return current value. (0-100)

Also you can dynamically change **args** with functions: **set_vertical**, **set_bar_color**, **set_bar_color_active**, **set_draggable**, **set_with_pointer**, **set_pointer_color**, **set_bar_line_width**, **set_pointer_radius**.




# Scroll layout
This layout can scroll content inside.
#### kindness.layout.scroll.vertical()
Create vertical scroll layout
#### kindness.layout.scroll.horizontal()
Create horizontal scroll layout

##### :add(widget)
Add a widget to the given scroll layout.

##### :reset()
Reset a scroll layout. This removes all widgets from the layout.

##### :scroll(val)
**val**: int, scroll layout content by given value.

##### :get_offsets()
Return current and maximum position.

##### :to_begin()
Scroll to begin.

##### :to_end()
Scroll to end.




# Relative layout
This layout can position content inside by given coordinate and size.
#### kindness.layout.relative(args)

##### :add(widget, args)
Add a widget to the given scroll layout.
**args**: table
* x: x coordinate in layout.
* y: y coordinate in layout.
* width: fit widget in this width.
* height: fit widget in this height.

##### :reset()
Reset relative layout. This removes all widgets from the layout.