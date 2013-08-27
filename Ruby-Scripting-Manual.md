# Datavyu Ruby API v1.0

## Introduction
The Datavyu scripting API provides a scriptable interface to Datavyu's database, allowing you to manipulate your data, print in any format you'd like, or check your data for errors. Described in this guide are the classes and methods available to you, along with examples. A [script repository](https://github.com/Datavyu/Datavyu-Example-Scripts) is available where many example scripts can be found.

The database is broken into three different conceptual pieces: Variables, Cells, and Arguments. Variables represent each column in the Datavyu spreadsheet, Cells represent the cells within each column, and Arguments represent the values each cell contains (including the standard values of onset, offset, and ordinal).

***

## Ruby Scripting Table of Contents
* ### [Basic Ruby Tutorial](http://www.ruby-lang.org/en/documentation/quickstart/)

* ### [[How to write scripts (with examples)]]

* ### [Script Repository](https://github.com/Datavyu/Datavyu-Example-Scripts)

* ### [Script API (for reference)](https://github.com/databrary/datavyu/blob/master/src/main/resources/Datavyu_API.rb)

* ### Classes (What stores the database in Ruby)
    * [[RVariable]] (Ruby representation of Datavyu Variables)
        * [[change_arg_name]] _Change the name of the argument in the variable_
        * [[add_arg]] _Add a new argument to a matrix variable_
        * [[remove_arg]] _Remove an argument from a matrix variable_
    * [[RCell]] (Ruby representation of Datavyu Cells)
        * [[change_arg]] _Change the value of a cell's argument_
        * [[print_all]] _Return a string representing all of the cells' arguments_

* ### Methods (Functions that help you do what you want to do)
    * [[getVariable]] _Retrieve a variable from the database_
    * [[setVariable]] _Write a variable back to the database_
    * [[createVariable]] _Create a new variable_
    * [[deleteVariable]] _Delete a variable from the database_
    * [[makeReliability]] _Shortcut method for creating a reliability column_
    * [[createMutuallyExclusive]] _Create a new column that is a combination of two others_
    * [[saveDB]] _Save a database to a file_
    * [[loadDB]] _Load a database from a file_
    * [[loadMacshapaDB]] _Load a MacSHAPA database into Datavyu_
    * [[transferVariable]] _Transfer a column from one database to another_
    * [[checkReliability]] _Shortcut method to check reliability on a column_
    * [[checkValidCodes]] _Shortcut method for checking for typos within codes_
    * [[getVariableList]] _Get a list of the names of all of the columns in the database_

***
