# Editing scripts
Scripts are just plain text files with a .rb file extension. Any text editor will work (such as Notepad or Textedit), however, there are some very nice text editors that can help identify errors and make Ruby scripts much easier to read by providing  syntax highlighting. We recommend installing and using one of the following programs for editing Ruby scripts (it'll be much easier on your eyes and brain):

* Windows
    * [Notepad++](http://notepad-plus-plus.org/) (free and open-source)
    * [Notepad2](http://www.flos-freeware.ch/notepad2.html) (free and open-source)
* Mac OSX
    * [gedit](http://projects.gnome.org/gedit/) (free and open-source)
    * [TextWrangler](http://www.barebones.com/products/TextWrangler/) (free)
    * [TextMate](http://macromates.com/) (paid)
* Linux
    * [gedit](http://projects.gnome.org/gedit/) (free and open-source)
    * [kate](http://kate-editor.org/) (free and open-source)

# Basic Script Format
**All scripts must include one line at the top in order to work**:
```ruby
require 'OpenSHAPA_API.rb'
```
What this line does is load all of the helper functions that help Ruby talk to the OpenSHAPA database. This line is necessary for all scripts that are run inside of OpenSHAPA.

The rest of the code generally goes between `begin` and `end` tags like so:
```ruby
require 'OpenSHAPA_API.rb'
begin
    # Do stuff here
end
```

# Script Example: Adding a cell to a variable