* [Slider widget](#slider-widget)
* [Scroll layout](#scroll-layout)
* [Relative layout](#relative-layout)
* [Animation](#animation)

# Slider widget
#### kindness.widget.slider(move, args)

**move**: function, called when value updated. (_default: nil_)

**args**: table of arguments:
* vertical: bool, set the slider to draw vertically. (_default: false_)
* bar_color: color for inactive part of bar. (_default: "#dddddd"_)
* bar_color_active: color for active part of bar. (_default: bar_color_)
* draggable: bool, change value, when move mouse with pressed button. (_default: true_)
* with_pointer: bool, draw pointer. (_default: true_)
* pointer_color: pointer color. (_default: "#dddddd"_)
* pointer_color_active: pointer color while dragging. (_default: nil_)
* bar_line_width: bar width. (_default: 2_)
* pointer_radius: pointer radius. (_default: 5_)
* min: minimal value (_default: 0_)
* max: maximum value (_default: 100_)
* step: change value by step (_default: 1_)
* snap: snap pointer to step (_default: false_)
* pointer: image for custom pointer (_default: nil_)
* mode: set how to draw slider: **stop**, **stop_position**, **over**, **over_margin** (_default: 'stop'_)
* initial: initial value, should be between min and max (_default: **min**_)
* before: function, called before update position by mouse (_default: nil_)
* after: function, called after dragging (_default: nil_)
* cursor: string, name of cursor which will be used when dragging (_default: "fleur"_)
* disabled: boolean, disable slider (_default: false_)

##### :set_value(val, silent)**
* val: int, set value.
* silent: bool, don't execute **move**. (_default: false_)

##### :get_value()**
Return current value. (0-100)

Also you can dynamically change **args** with functions: **set_vertical**, **set_bar_color**, **set_bar_color_active**, **set_draggable**, **set_with_pointer**, **set_pointer_color**, **set_bar_line_width**, **set_pointer_radius**.




# Scroll layout
This layout can scroll content inside.
#### kindness.layout.scroll.vertical(args)
Create vertical scroll layout
#### kindness.layout.scroll.horizontal(args)
Create horizontal scroll layout

**args**:
* **scrollbar**: boolean, draw scrollbar. (_default: false_)
* **scrollbar_hover**: boolean, show/hide scrollbar when mouse enter/leave. (_default: false_)
* **scrollbar_ontop**: boolean, draw scrollbar on widgets instead of occupy space. (_default: false_)
* **custom_pointer**: boolean, draw scrollbar slider widget with custom pointer. (_default: true_)

For other scrollbar args see **kindness.widget.slider**.

##### :add(widget, position)
Add a widget to the given scroll layout.
* **widget**: widget to add
* **position**: integer, position for widget, 1 for place to begin, by default place to end of layout.

##### :remove(arg)
Remove widget from scroll layout.
* **arg**: can be number (position) or widget to delete 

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



# Animation
This is experimental feature, so use it carefully.
#### kindness.animation.animate(obj, to, args)
**obj**: it can be _clien_, _wibox_, or other table.

**to**: table with **obj**'s args and final values for them.

**args**:
* **method**: name of functions that express how slow/fast the interpolation happens. For valid values see https://github.com/kikito/tween.lua#easing-functions. More about this functions: http://easings.net/.
* **duration**: int, means how much the change will take until it's finished.
* **timeout**: timeout between animation steps. It's good idea to set it around 1/60.
* **dt**: time spend from previous step. Normally it's should be equal to _timeout_.
* **onupdate**: function, execute every step of animation.
* **after_func**: function, execute at the end of animation.

Other functions is a useful shortcuts for **kindness.animation.animate** function.  

#### kindness.animation.fadeOut(obj, args)
For other args see **kindness.animation.animate**.

**args**:
* **opacity**: opacity final value. (_default: 0_)
* **after_func**: by default set visibility to false and return opacity to 1.

#### kindness.animation.fadeIn(obj, args)
For other args see **kindness.animation.animate**.

**args**:
* **opacity**: opacity final value. (_default: 1_)

#### kindness.animation.move(obj, args)
For other args see **kindness.animation.animate**.

**args**:
* **x**: x final value. (_default: obj.x_)
* **y**: y final value. (_default: obj.y_)

#### kindness.animation.resize(obj, args)
For other args see **kindness.animation.animate**.

**args**:
* **width**: width final value. (_default: obj.width_)
* **height**: height final value. (_default: obj.height_)
* **x**: x final value. (_default: obj.x_)
* **y**: y final value. (_default: obj.y_)
* **dir**: resize **to** direction. Direction point will be static. Available values: tl, t, tr, l, c, r, bl, b, br. (_default: 'tl'_)
* **relative**: bool, use kindness.layout.relative to prevent resize content inside wibox. (_default: false_)


#### kindness.animation.slideOut(obj, args)
For other args see **kindness.animation.animate**, and **kindness.animation.resize**.

**args**:
* **after_func**: by default set visibility to false and return original wibox geometry.


#### kindness.animation.slideIn(obj, args)
For other args see **kindness.animation.animate**, and **kindness.animation.resize**.

**args**:
* **dir**: resize **from** direction. Direction point will be static. Available values: tl, t, tr, l, c, r, bl, b, br. (_default: 'tl'_)


#### kindness.animation.moveOut(obj, args)
For other args see **kindness.animation.animate**, and **kindness.animation.move**.

**args**:
* **dir**: move **to** direction. Available values: tl, t, tr, l, c, r, bl, b, br. (_default: l or r, which is neares_)
* **after_func**: by default set visibility to false and return wibox to original coordinates.


#### kindness.animation.moveIn(obj, args)
For other args see **kindness.animation.animate**, and **kindness.animation.move**.

**args**:
* **dir**: move **from** direction. Available values: tl, t, tr, l, c, r, bl, b, br. (_default: l or r, which is neares_)