Creating a new Flashdown file
-----------------------------

Creating a Flashdown file is easy, just create a file with an ending of either `.fd` or `.flashdown`.

Editing a Flashdown file
------------------------

Flashdown files are just plain text files. This means that you can edit them with any text editor (e.g. Notepad++, TextEdit, Vim, etc.)

Creating flashcards
-------------------

You can create a flashcard in a Flashdown file using the short or long syntax.

### The short syntax

The short syntax is used for short definitions. It only takes up one line. It looks like this:

    front of the card | back of the card

It is on **one** line. The front and the back are separated by a `|`. Here's an example:

    :id-of-the-card
    Newton's second law | F = ma

### The long syntax

The long syntax looks like this:

    :id-of-the-card
    this is the
    multiline
    front of the card
    -----------------
    this is
    the back of the 
    card

This lets you write bigger, multi-line flashcards

### The one rule

The only rule with writing flashcards is:

> There must be a new line between each flashcard

Example:

    :1
    word | the definition of the word

    :2
    another word | the definition of this other word

    :3
    the last word | the definition of the last word

or,

    :1
    word | the definition of the word

    :2
    a multiline
    flashcard
    -----------
    with two
    sides to it

    :3
    the last word | the definition of the last word

This way, the program can differentiate between the flashcards.