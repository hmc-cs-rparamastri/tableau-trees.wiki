# Evaluation
## Implementation
For evaluation, I've tried to create some tableau trees from my CS 81 assignments.
So far, the trees have been drawn correctly using the default graphviz engine.
I think the design gives enough information for any tableau tree to be drawn accurately.

## User testing
I've asked some people to try out the DSL.
I show them a tree which was produced by some example code, explain some features from the syntax:
+ `>`s denote the beginning of a node.
+ Number of `>` denote the depth of a leaf.
+ Children of a node should be specified after their parent, before a node at the same depth as their parent.
+ Symbols work like LaTeX but with `$` instead of `\`.
+ Semicolons denote the end of a line.

I remove the example code and show them a tree and ask them to describe the tree using the syntax I showed.
Their code can be found [here](../../testing/).

### Feedback
Testers have said that it's intuitive, one said "it's very easy to use." 
Which is nice.
None of the testers had any experience in using LaTeX to use tableau trees, so I don't know if people would prefer this over LaTeX.
But I'm fairly certain that the language is more intuitive than LaTeX.

Everybody was able to replicate the given tree, after some trial and error.
It was nice to see some people switching between writing some code and seeing what it produces.
This made me realize that a user cannot write one child and see what their tree looks like so far, since the language requires two children.
I don't think I will fix this particular drawback, but I should write an error message for this scenario.

It was interesting to see how people formatted their code differently.
I noticed that an error would arise if people defined two nodes of the same depth in the same line,
since the implementation currently assigns supposedly unique IDs to each node based on depth and line number.

Testers were able to interpret error messages, specifically the error message for an undefined symbol or a `$` unattached to a symbol name.
However, the error does not provide a line number, so that's definitely something I should work on.
In addition to that error, warning messages suggesting line breaks would be helpful, because people forget them.
It would also be helpful if the program can do some parentheses matching and alert users if they have an unpaired parenthesis.
The program still prints out `Drew to <file>`, even when an error is thrown, which should not happen.

A more minor issue, one tester would default to using backslash as the escape character for symbols out of habit from LaTeX.
I realize that it might be annoying for people to use this DSL if they are used to LaTeX, so I might switch the escape character to backslash.
People probably strongly associate backslash with escape character than they associate the specific commands `\lnot`,`\lor`, etc. with logic symbols.

## Evaluation plan
In my evaluation plan I said I would test the project by drawing weird trees and doing user testing.
I still need to test the design with someone who has used a LaTeX package for trees before to see how it fares in comparison.
I should also draw weirder trees than the trees I had to draw for 81 assignments.

# Compromises
Initially I wanted users to be able to write multiline nodes and for the program to figure out to put newlines as appropriate.
However, it was difficult to ignore whitespace outside the body of the tree and have it be meaningful within the tree.
So I used semicolons to denote newlines.
A benefit of this is that users can have more freedom in organizing whitespace in their code.
I'm not set on using semicolons as the delimiter for this purpose.
Users tend to put them at the end of every line, even when they're not needed (i.e. the final line of the node).
This is probably because of experience in languages where semicolons are necessary at the end of lines.

# TODO
I have not implemented the feature that allows users to define their own symbols or override symbols.
As mentioned before, there needs to be more error messages for different cases and existing error messages should be more helpful.
For a stretch goal, I could write warning messages for things that are not crucial to the rendering of the tree, such as having mismatched parentheses.