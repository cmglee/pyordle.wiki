<img align="right" width="256" alt="Pyordle on Pydroid 3" src="https://user-images.githubusercontent.com/100518508/155896707-1249f0ad-e4dc-4a37-b2e9-e987c81989b1.png" />

# _Learn Python with Pyordle!_

Pyordle is a Python 3 implementation of [a popular online word game in 2022](http://nytimes.com/games/wordle). It is for teaching Python basics and is thus not of professional code quality. The basic version is text-only; optional enhancements include a graphical user interface, and a solver to automatically solve similar puzzles or give hints to the player.

# Links

### Required files
* [pyordle_answers.txt](http://github.com/cmglee/pyordle/raw/main/pyordle_answers.txt)
* [pyordle_valid.txt](http://github.com/cmglee/pyordle/raw/main/pyordle_valid.txt)

### Game implementations
* [Sample code with GUI and solver, hint and demo modes](http://github.com/cmglee/pyordle/raw/main/pyordle.py)
* [Sample implementation with solver, hint and demo modes as a single file on online-python](http://online-python.com/nWcjAypeDZ)
* [Original](http://powerlanguage.co.uk/wordle)
* [Hello Wordl](http://hellowordl.net)

### Python interpreters
* Online: [online-python](http://online-python.com) – must open pyordle_answers.txt and pyordle_valid.txt as tabs, no tkinter
* Online: [onlinegdb](http://onlinegdb.com/online_python_interpreter) – must open pyordle_answers.txt and pyordle_valid.txt as tabs, broken tkinter
* Windows: [single-file Python interpreter](http://github.com/manthey/pyexe/releases) – no tkinter
* Android: [Pydroid 3](http://play.google.com/store/apps/details?id=ru.iiec.pydroid3) – cannot call with command-line arguments, contains ads

# Agenda

### Intro

* about me
* about this course
* tell us your
  * name
  * programming experience
  * what you hope to get from this course
* about Python
  * Python 2 vs 3 (print, input, strings, /, names of things etc)
* set up Python

<img align="right" width="256" title="Game mode" alt="Pyordle on Notepad++ NppExec" src="https://user-images.githubusercontent.com/100518508/155897984-70ca348f-f72b-4f21-9875-0cdd7dfba1a1.png" />

### Basics

* print
* simple variables
  * naming conventions
  * **int**
  * **float**
  * **bool**
* strings
  * multiline strings
  * extracting characters
  * **lower**, **upper**
* operators
  * precedence
  * **/**
* shortcut operators (e.g. **+=**)
* **input** vs **raw_input**
* **.format** vs **%**
* multiline commands (**\\**)
* multicommand lines (**;**)
* comments
* indentation
* functions
  * default parameters
  * return
  * global

``` Exercise 1: Have a go at exercise 1 in the sidebar! ```

<img align="right" width="256" title="Hint mode" alt="Pyordle in hint mode on Linux" src="https://user-images.githubusercontent.com/100518508/155899990-4b549f86-e72d-464f-8704-06e6235d671c.png" />

### Simple multi-element datatypes

* **list**
* **tuple**
* **set**
* **dict**
* list comprehension
* **len**
* **range**
* **join**
* extracting elements
  * reversing a list

### Handling local files

* reading files
* writing files

``` Exercise 2: Read word lists into sets ```

### Flow control

* **if**, **elif**, **else**
* **while**
* **for**
  * **enumerate**
  * **items**, **keys**, **values**
* **break**
* **continue**

``` Exercise 3: Input valid guesses ```

### More I/O

* command-line parameters
* Web access

<img align="right" width="256" title="Solver mode" alt="Pyordle in solver mode on Linux" src="https://user-images.githubusercontent.com/100518508/155899991-fd06a622-ab23-498c-bc75-64a84008b9c9.png" />

``` Exercise 4: Think up an algorithm to evaluate players' guesses ```

### More advanced stuff

* **sorted**
* **lambda**

``` Exercise 5: Display the results and end-game messages ```

## Not covered

* object-oriented (**class**)
* exceptions
* multithreading
* regular expressions
* specific applications
  * advanced games (Pygame, PyOpenGL)
  * numerical computing and statistics (numpy, scipy)
  * imaging (PIL, OpenCV)
  * machine learning (PyTorch, TensorFlow)
