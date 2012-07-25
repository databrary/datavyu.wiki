This is a detailed guide on how to write scripts, and some of the different things that you can do with them. For a more in-depth discussion of each particular method and function, please see the rest of the [[Ruby Scripting Manual]].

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

# Things you should know before starting
* Each cell has three required fields: onset, offset, and ordinal. Each cell also has at least one argument. 
* In Ruby, onset, offset, and ordinal are all integers, not strings, and onset and offset are given in **milliseconds** from the beginning of the video (or other data stream), starting at 0.
* A cell's arguments are all represented as strings, so if you want to do math with a coded argument, you need to convert it to a number first. You do not need to do this with onset, offset, or ordinal. Those are already numbers. You can do this like so:
```ruby
# Set up a variable with a number as a string
a = "5"
# Convert it to an integer and save it to a new variable
b = a.to_i
# Print some math result
puts b + b
```
* To print something to the console, you have two options: the `p` command and the `puts` command. When in doubt, use `p`, as it will properly format arrays and lists in readable format, instead of mushing them all together like `puts` does. Use them like this:
```ruby
# Print 5
p 5

# Also prints 5
p 5

# Now to show the difference, print a list
p [5,6,7,8,9]
puts [5,6,7,8,9]
```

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
    # Get the variables that we want to work with

    # Do something to those variables

    # Write our changes to those variables back to the database
end
```

>> **Scripting Tip**: Anything that comes after a `#` character on a line in Ruby is a "comment", which means it won't be run. Use this to explain what you are doing in the code so you remember when you look at the script 6 months from now. This will be used heavily in the examples.

# Script Examples
* [Example-Template.opf](Example-Template.opf)

Lets walk through building a script. For the sake of this example, we'll be using the simple template in the link above. It contains an ID variable with some basic information such as subject number, testdate, birthdate, and condition. Then there is a trial variable that has two arguments: trialnum and outcome. Trial has no cells in it yet. We're going to be modifying this file, so download it and load it up into OpenSHAPA!

## Loading OpenSHAPA Variables into Ruby
Most scripts begin by first loading the variables we want to work with into Ruby. To do this, we use the function [[getVariable]], which takes a parameter that is simply the name of the variable in OpenSHAPA. It returns the Ruby representation of the variable, which is what we work with. Eventually, we will save any changes to that variable back to the database.

>> **Scripting Tip**: In order to work with a variable in Ruby, it must first be loaded with [[getVariable]]. In order for any changes to that variable to be saved back to OpenSHAPA, you have to send it back from Ruby to OpenSHAPA with [[setVariable]]. Otherwise, any changes done to the variable are not saved (which can be a useful feature).

Example of how to load a variable into Ruby:
```ruby
require 'OpenSHAPA_API.rb'
begin
    # Load the OpenSHAPA variable "trial" into Ruby variable called trial.
    # The left hand side of this equation is the name of the Ruby variable.
    trial = getVariable("trial")
end
```

## Adding arguments to a variable
Now we probably want to do something with that variable that we just loaded.
Lets start by doing something simple, like adding arguments to a variable.
We use a method called "add_arg" to do this.
As hopefully you remember from your Ruby tutorial, methods are functions that are part of classes. 
In this case, [[add_arg]] is a method of the [[RVariable]] class.
The basic idea is that a method "belongs" to an instance of a class, so using the above example, the RVariable trial "owns" a function called [[add_arg]] that will add an argument to its cells.

This somewhat confusing thing is probably most easily seen in an example:
```ruby
require 'OpenSHAPA_API.rb'
begin
    # Load the OpenSHAPA variable "trial" into Ruby variable called trial.
    trial = getVariable("trial")

    # Now that trial is loaded, lets add an argument called "unit" to it, which would be used
    # in the experiment to record which unit some equipment was at (or anything, this is OpenSHAPA after all)
    # Notice how this method is called differently than the getVariable function.
    trial.add_arg("unit")

    # Now we have to write back our changes
    setVariable(trial)
end
```

## Adding cells to a variable
Lets do something a little more interesting than just adding an argument.
Lets add some cells to a column.
Say that we know that a new trial starts every minute from 0 to 4 minutes, yielding 5 trials. We want to make a new blank cell for each of these trials with the onset set to that time, so it is easy for the coder to code them.
```ruby
require 'OpenSHAPA_API.rb'
begin
    # Load the OpenSHAPA variable "trial" into Ruby variable called trial.
    trial = getVariable("trial")

    # We need to loop 5 times from 0 to 4
    for i in 0..4
        # Calculate the onset time that we want to set
        # Remember that all times in OpenSHAPA are milliseconds
        time = i * 1000 * 60

        # Create the new cell.
        cell = trial.make_new_cell()

        # Now change the onset of the cell we just created
        cell.change_arg("onset", time)
    end

    # Now that the loop is finished (we're outside of the end), write
    # it back to the database
    setVariable(trial)
end
```

## Adding a new variable
Adding a new variable is also pretty easy, and is done with the [[createVariable]] function.
The first parameter of createVariable is the name of the new column, and all subsequent parameters are arguments to add to the variable. For example, if we wanted to make a variable called step with three arguments called foot (for the left or right foot), ht (for heel or toe), and direction (forward or backward step), we would do the following:
```ruby
# Create a new variable
require 'OpenSHAPA_API.rb'
begin
    # Create the new variable with three arguments
    step = createVariable("step", "foot", "ht", "direction")

    # Now write it back to the database as a variable without any cells
    setVariable(step)
end
```

## Checking for typos

## Making a reliability variable

## Checking reliability

## Printing your data