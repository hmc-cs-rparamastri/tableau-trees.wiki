# Project description

## Motivation
The project aims to create a user-friendly interface for typesetting tableau trees.
The interface is designed primarily for students taking CS 81 at Mudd.

Currently, a lot of CS 81 students digitally draw their tableau trees on Google Sheets.
This method involves arranging text boxes and arrows, which is quite cumbersome.
Logicians use typesetting DSLs such as LaTeX, but the learning curve for LaTeX is challenging. 
Studying the syntax may not be worth it if one only needs to typeset trees.
It seems like a DSL that is built for simpler tableau trees with a more accessible syntax is a good solution.

## Language domain
The domain is illustrating logic,
constructing and drawing tableau trees is a method of proving statements.
Students who are studying logic are expected to draw these tableau trees.
However, methods to digitally draw these trees could be improved and tailored for students instead of experts of the domain.

As mentioned before, logicians use several [LaTeX packages](https://www.logicmatters.net/latex-for-logicians/trees/) for drawing trees.
These packages share at least one common feature in their syntax.
For example, the syntax's structure represents the structure of the tree being illustrated.
[Qtree](http://www.essex.ac.uk/linguistics/external/clmt/latex4ling/trees/qtree/) uses square brackets to group trees and subtrees within trees.
So this DSL may follow this pattern and represent subtrees by grouping them similarly.
As opposed to how trees are represented in DOT, where this structure is not apparent since the language describes trees by specifying edges between nodes.
I plan to study the syntax of these packages to determine which features would be appropriate for my intended users.

## Language design
At its core, my project aims to design an intuitive syntax for representing binary trees with multi-line nodes.
These are characteristics that distinguishes tableau trees from general graphs and trees.

### Input and Output
The user describes, using the designed syntax, a tableau tree that they want to draw in a text file.
A program then reads this text file and uses that information to produce an image of the desired tree.
To draw the tree, the program translates the user's input into syntax for an existing tool that can draw a graph.

In addition to this, the user could also specify what set of logic symbols they want to use for their tree.
For example, "not" can be represented with ! or ¬.
The program should have default values so the user does not need to specify the logic symbols every time, only when they have a preference different from the default set.
The default set will be the set of symbols used in CS 81.
If the user specifies their own set of symbols, the program will translate their tree representation so that the resulting tree will use the user's symbols.

As an alternative to this design, Jeb suggested that the DSL be an internal DSL within LaTeX so users can incorporate trees into their TeX document.
This would certainly make the DSL more accessible to a lot of people, since LaTeX has a large user base.
However, I don't think I will implement this design since I suspect LaTeX will be a more difficult host language.
Furthermore, most CS 81 students do their homework on Google Docs so this feature will help only a select few.

### Errors
The user could cause a syntax error if they structure their code improperly,
similar to how indenting your Python code inconsistently would cause an error.
For example, the user can group text for a single node wrong to cause a syntax error;
their parentheses, curly braces, or square brackets might not match up.

I plan to have a set of commands for users to specify a logic symbol.
The user can cause a compile-time error if they try to invoke a logic symbol by a command that is not recognized.
If the user tries to draw a node that has more than two children, this should cause a compile-time error.
Since tableau trees are all binary trees, maybe the syntax can be designed such that attempting to draw trees that is not a binary tree could be a syntax error instead.
The program can write to an output file or an output stream to notify the user of syntax and compile-time errors.

Run-time errors can result in malformed trees.
For example, the spacing between nodes or between characters could be too narrow.
I'm not sure how to tell the users what went wrong.
Ideally, the user does not have to stare at their malformed tree to determine the error in their code.