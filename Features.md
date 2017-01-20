# Current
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

# Future
* Save and open a JSON file that stores all the information about the raster that cannot be exported.
* Support web browsers other than the latest version of Google Chrome.
* 256 colours.
* Keyboard shortcuts.
* Underline cell property.
* Resize raster and automatically detect if resizing would help for importing and exporting (e.g. avoid cropping and too much white space).
* Follow the cursor in text mode.
* Apply other cell properties independently of each other.

# Research
* Drawing mode that translates mouse movements into individual cell characters to achieve "smarter" drawing by calculating angle of mouse movement and/or identifying mouse movement into one character from a library per cell.
* Import shell script, some features may be able to be read easily such as colours but it could be hard to interpret other syntax that is not as relevant.
* Allow changing the font to other monospace fonts on the client, JavaScript does not seem to have permissions to know the fonts supported though.