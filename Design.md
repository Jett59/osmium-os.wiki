# Objective

* To make an operating system like a single modular program
* To make the file system well organised and free of abbreviations
* Optimise usability and reliability 
* Build a general purpose operating system
* To include a native advanced coding language as the shell

## Architecture
* Use a micro-kernel architecture

## File System
* main categories at top level e.g. drivers
* sub-categorisation is defined by high level categories e.g. storage/intel/
* documentation for all categories
* files advertise their structure, search terms and any text blocks for full text search
* keep to 3-4 levels deep

## Shell
* Shell is a series of rust functions
* Don't duplicate built in rust functions (just call them!)
* Duplicate standard linux shell apps e.g. cat, tail, head, grep, find as rust functions with better names (no abbreviations)
* You can add your own function by typing fn and then a new function
* You can optionally persist your function so it becomes a permanent part of the os
* You can find an existing function (including system functions) and edit them
* You can delete your own functions
* You can copy any function
* You can perform a hot-reload on the kernel if you have modified a kernel function
* You can put a function in a module
* By default all functions you write are in your own username module e.g. luke. but you could choose to put your functions/modules in the global module

## Multi-Tasking
* Support async/await multi-threading
* Support rust threads
