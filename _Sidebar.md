### [Solution template](https://raw.githubusercontent.com/cmglee/pyordle/main/pyordle_step_0.py)

The "Solution template" link above gives an outline of the text-only game. Comments marked **TODO:** and **...** are to be completed by the learner.

In exercise 1,
* try to understand the workflow
* implement **display_message** to print a newline followed by the message given
* randomly pick a word from **answer_s** as **answer**

### [Solution for exercise 1](https://raw.githubusercontent.com/cmglee/pyordle/main/pyordle_step_1.py)

For exercise 2,
* copy [pyordle_answers.txt](http://github.com/cmglee/pyordle/raw/main/pyordle_answers.txt) and [pyordle_valid.txt](http://github.com/cmglee/pyordle/raw/main/pyordle_valid.txt) to the same folder as the Python script
* read these word lists into sets **answer_s** and **valid_s**

### [Solution for exercise 2](https://raw.githubusercontent.com/cmglee/pyordle/main/pyordle_step_2.py)

As exercise 3,
* implement **input_guess** to accept a valid guess from the player

### [Solution for exercise 3](https://raw.githubusercontent.com/cmglee/pyordle/main/pyordle_step_3.py)

In exercise 4,
* implement **evaluate_guess** to populate **guess_mark_l** with the correct "colours"

### [Solution for exercise 4](https://raw.githubusercontent.com/cmglee/pyordle/main/pyordle_step_4.py)

For exercise 5,
* implement **display_result** to tell the user the result
* display appropriate message when a game ends

### [Solution for exercise 5](https://raw.githubusercontent.com/cmglee/pyordle/main/pyordle_step_5.py)

As optional exercises,
* implement a **hint** mode to suggest possible words to the player
* implement a **demo** mode to let the computer play itself
* implement a **solver** mode to let the computer solve a third-party puzzle
* implement a graphical user interface using **tkinter**

The modes can be either read from a command-line argument or hardcoded.

### [Solution for optional exercises](https://raw.githubusercontent.com/cmglee/pyordle/main/pyordle.py)

If your environment does not support reading local files, such as some online interpreters, below is a version with the word lists compressed and encoded into the Python script under the comment **## Read words** (how it works is beyond the scope of this course!)

### [Solution for optional exercises as a single-file](https://raw.githubusercontent.com/cmglee/pyordle/main/pyordle_single_file.py)
