# Design notebook entry

## Last week's critique

Last week's critique persuaded me to keep the `;` delimiter for newlines.
I decided to just add warnings instead of modifying the language.

## Description

I implemented user-defined symbols and fixed the ambiguous grammar.

I restructured how the program determines the structure of the tree.
Hopefully, the code is much clearer now.

I added a lot of error messages and warnings, for various scenarios a user might run into.

I also used PyInstaller to get an executable, which seems to be the easiest way for a user to use the language.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I still need to draw weird trees to see if the program can handle them.

I should probably do more user testing to see if I missed any common errors.

**What questions do you have for your critique partners? How can they best help
you?**

It would be great if they could go over some error messages and tell me if they are helpful in debugging.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

Around 3 hours. Counting the week before, then it's around 10 hours.