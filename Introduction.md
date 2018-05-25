
# jinstr
Python/Javascript/HTML-based instrumentation/automation environment for local/remote system control and monitoring

### Features: ###
* Completely Offline
* Beautiful
* Drag and drop customizability.

## Directories: ##

* **src:** Contains the following directories:
    * **js:** Javascript source files (keep them separate for now)
    * **css:** CSS source files (keep them separate for now)
    * **python:** Python source files (keep them separate for now)
* **examples:** Example html and Python pages for individual module demos (currently front-end focused, will add back-end examples eventually)


## Front-End Modules ##

All modules are based off the Item class, which creates a container. When you create a module, you return the Item class.
Below are the front-end modules and their descriptions.

### `Item` (super-class) ###
```
var item = Item(name);
```
All sub-class modules should and will return this "item" var.

##### Attributes (not a full list) #####
* `unique` Unique ID (used for UI)
* `type` Type of module
* `container` Actual DIV of the object


##### Useful Functions #####
* `setType(type)` sets the `type` variable in Item
* `setSize(width,height)` in pixels and adds `30px` to the top for the header
* `itemDidMove` Function that can be overridden when Item has finished dragging
* `step()` Function that can be overridden
* `update()` Function that can be overridden 
* `log(type,data,extra="")` Logs specific values: `type` is of LOG enum values.
* `logCall(funcname,message="")` Logs function calls
* `get()` Get values specific to type
* `action()` Function that can be overridden. Called to request something

### `Plot` ###
```
var item = Plot(title, type, width, height, x_range, y_range, num_traces, colors) {
```
* `title`: Name
* `type`: `BAR` or `LINE` (bar or line graph)
* `width`:  Width of plotter in pixels (integer)
* `height`: Height of plotter in pixels (integer) (not of the element)
* `x_range`: Number of data points to be displayed in intial rendering (integer)
* `y_range`: Initial y-axis range (two-long array: `[min_y, max_y]`)
* `num_traces`: Number of traces to plot (integer)
* `colors`: Colors for plots (array of strings...either hex values (e.g. `#00FF00` for bright green, for example or `green` and other standard D3-colors


##### Functions #####
* `step(values)`  Appends to the end of the graph (ONLY WORKS WITH LINE GRAPHS)
* `update(values)` Updates the entire graph

```
item.step([2,3]);
```

### `Div_Render` ###
Displays HTML/JS code

```
var item = Div_Render(title,width=300,height=300){
```

##### Functions #####
* `update(data)` Update the HTML element with raw HTML. JS scripts should work as well.


### `Numerical_Display` ###
Literally Displays a number

```
var item = Numerical_Reporter(title,range,color,bg_color,precision=null);
```
* `title`: The title you'd like to show up for your plot
* `range`: If you'd like to limit the displayed numerical range use this. It needs an array of `[low_limit,high_limit]`.  If you'd like to avoid using this, specify a `range` of `[,]` (Maybe?)
* `color`: Color of the displayed font
* `bg_color`: Background color of the displayed font.
* `precision`: formats the number to that precision

##### Functions #####
* `step(value)`  Changes the number
* `get()` Returns `[angle_rads,magnitude]`

### `PushButton` ###
Push a button

```
var item = PushButton(title,label,color=null,bg_color=null);
```
* `title`: The title you'd like to show up for your plot
* `label`: What you want the button to say
* `color`: Color of the displayed font
* `bg_color`: Background color

Will call `action()` when pressed


### `Toggle` ###
On/Off
```
var item = Toggle(title,names=["OFF","ON"]);
```
* `title`: The title of the toggle you'd like to see
* `names`: A two-long array specifying the "0" and "1" terms for the switch, respectively

##### Functions #####
* `update(value)`: Updates button to `True` or `False`
* `get()`: Returns `True` or `False` if the button is on

### `Slider` ###
It slides...
```
var item = Slider(label, rrange, resolution, toggle);
```

To manually build a slider, you need to specify everything except a socket, which is optional:

* `label`: The name for the slider, can be the same as div_id
* `rrange` : Range of slider `[min,max]`
* `resolution` : The resolution that the slider value will change as it is automated or controlled
* `toggle`: True/False to show the ability to alternate between min and max values.

##### Functions #####
* `update(value)`: Updates slider to value
* `get()` Returns `value`

### `Joystick` ###
The title is sufficient enough.
```
var item = Joystick(title,color = "red");
```

##### Functions #####
* `get()` Returns `[angle_rads,magnitude]`


### `VideoFrame` ###
On/Off
```
var item = VideoFrame(title,size,feedurl);
```
* `title`: The title of the toggle you'd like to see
* `size`:  In the format of `[width,height]`
* `feedurl`: url. Remember your https! JK.

##### Functions #####
* `update(url)`: Updates the frame


## Helpers ##

### ItemTemplate ###
Should you want to create your own item, use this class to get you started!

### Logger: ###
Does logging for you! Auto initialized in item.js
##### Functions: #####
* `initialize()` Resets logger
* `log(item,type,message,extra)` type is of LOG enum and item is of Item class
* `download(name,csv)` name is file name and `csv` is a boolean (false returns a JSON)

### LOG Enum ###
* `const LOG` 
	* Values `LOG.SYSTEM` `LOG.WARNING` `LOG.ACTION` `LOG.DATA`
	*  To Stringify `LOG.getName(type)`

## Module State

Currently I'm working on allowing the saving of system state so that you can easily reload a page and all the slider settings as needed.  AS a result, all front-end modules in the page will be able to return their system state such as zoom levels, current slider values, etc...


## Important!!

A copy of `socket.io.js` from <a href="https://github.com/socketio/socket.io-client" target="_blank">here</a> is being used for local development.

## Other libraries:

* Currently we're using <a href="https://refreshless.com/nouislider/download/" target="_blank">the no ui slider</a>
* Also we're using <a href="https://packery.metafizzy.co/" target="_blank">Packery</a> 
* <a href="https://draggabilly.desandro.com/" target="_blank">Draggability</a> as well
* https://refreshless.com/wnumb/
* Bootstrap
* NippleJS (for the joystick)
* D3 for the graphs



Maintainer: Kevin Fang (TheReddKing)