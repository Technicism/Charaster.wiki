# Current
These features currently have been addressed (but they may need improvements due to bugs, etc.):
* Character, foreground colour, background colour, bold and italic cell properties.
* Pencil, text, eraser, line, rectangle, flood fill and select tools.
* Apply character, foreground colour and background colour cell properties independently of each other.
* Export as plain text, shell script and image.
* Import whole plain text files to be rendered as raw text.
* Zoom in, out and reset the raster level.
* Pan around raster using scrollbars, middle click and arrows keys.
* Raw text copy and paste.
* Cell copy and paste.
* Visual grid that can be toggled on and off.
* Switch between themes.
* Undo and redo.
* Keyboard shortcuts.
* Resize and auto-crop raster.

# Future
These features should be straightforward to implement:
* Save and open a JSON file that stores all the information about the raster that cannot be exported.
* Support web browsers other than the latest version of Google Chrome.
* 256 colours.
* Underline and strike-through cell property.
* Export with option to remove unneeded empty cells (i.e. an extension of auto-cropping). 
* Follow the cursor in text mode.
* Apply other cell properties independently of each other.

# Research
These features are expected to be harder to implement and would therefore require research into doing so:
* Drawing mode that translates mouse movements into individual cell characters to achieve "smarter" drawing. Could use angles between points and/or OCR.
* Import shell script, some features may be able to be read easily such as colours but it could be hard to interpret other syntax that is not as relevant.
* Allow changing the font to other monospace fonts on the client, JavaScript does not seem to have permissions to know the fonts supported though.
* Handle larger raster sizes as the HTML canvas is quite [limited in size](http://stackoverflow.com/a/11585939) and there is also very noticeable performance degradation when the amount of cells increases. A possible way to address this is for the canvas to behave as a window that only renders what can be seen by the client. This means that extra work is required to handle non-native panning of the raster shown in the canvas.