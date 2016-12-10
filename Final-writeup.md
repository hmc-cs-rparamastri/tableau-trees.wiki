# Introduction
The project aims to create a user-friendly interface for typesetting tableau trees. The interface is designed primarily for students taking CS 81 at Mudd.

Currently, a lot of CS 81 students digitally draw their tableau trees on Google Sheets. This method involves arranging text boxes and arrows, which is quite cumbersome. Furthermore, if their text requires logic symbols, users would have to copy and paste in unicode symbols. Domain experts such as logicians use typesetting DSLs such as LaTeX, but learning LaTeX is challenging. Studying the syntax may not be worth it if one only needs to typeset trees. It seems like a DSL that is built for simpler tableau trees with a more accessible syntax is an appropriate solution.

The language provides a simple syntax such that the user can convey the minimum amount of information necessary to construct a readable tableau tree.

# Language Design
The computation model of the language is data interpretation.
Users write their description of the tree (in the language's syntax) into a text file.
Then, they run a python script in the command line that reads the text file and produce an image file of the tree described in the file.

Since the language is designed specifically for drawing tableau trees, the user will not have to deal with boilerplate code like they would need to use in general purpose languages.
The syntax is also designed to reflect the structure of a tableau tree so that it's easy for users to see how their code translates into a tree.
As opposed to general purpose languages, where the syntax is not tailored to tableau trees.

The main data structure in the language is the description of the tree, which consists of nodes.
The user creates a tree by defining nodes with a particular syntax.
The nodes have a depth and text.
For a node
```
>>> A B C;
D
```
the depth is 3 due to the three `>` symbols and the text is `A B C\nD`.
The way the nodes are positioned specifies the structure of the tree.
Children are one level deeper than their parents and are defined after their parent, before another node of the same depth as their parent.

Children of a node is one layer deeper than their parent and must be placed immediately after their parent, not after a node of the same depth as their parent.
The placement is better described with an example.
We can start constructing a tree represented the root node *A*.
```
> A
```
*A*'s children, would be one level deeper than *A*.
To convey that *A* has two children *B* and *C*, we write
```
> A
>> B
>> C
```

Now suppose that *B* has children *D* and *E*.
To specify that they are *B*'s children, we place *D* and *E* between *B* and *C*
```
> A
>> B
>>> D
>>> E
>> C
```
If they were *C*'s children, we would write
```
> A
>> B
>> C
>>> D
>>> E
```

Users can define symbols for the text of a node.
For example, they can type in `$implies` to get an implies arrow.
This saves users the trouble of copying and pasting unicode symbols.

When something is wrong (or is possibly wrong) in the user's text file, the Python script prints out an error message and a traceback.
+ It warns the user if they have trailing newlines in their node, which could deform the tree.
+ It throws an error if the user tries to use a symbol it does not recognize.
+ It warns the user if they are overriding an existing symbol without explicitly stating that they are overriding the symbol.
+ It throws an error if it cannot construct the tree, most likely because the user has misplaced nodes or specified the wrong depth.

## Other DSLs in the domain
There are LaTeX packages that logicians use for drawing trees.
[Here](http://www.logicmatters.net/latex-for-logicians/trees/) are some examples.
However, installing LaTeX is not very easy as the common TeX distributions are quite large.
LaTeX also has a steep learning curve, which may not be worth it for someone who only needs to draw logic trees.

[prooftrees](http://ctan.org/pkg/prooftrees) seems to be the most comprehensive package for drawing trees.
There is a lot of customization available, as seen on page 5 of their documentation. 
It lets programmers pick their set of logic symbols, and preferred format, and even allows color coding. 
It also lets the programmer thoroughly annotate their trees.
The drawback to this is that it is more customization than the typical CS 81 student needs.
This clutters up the syntax for someone who is unfamiliar with it.

[Qtree](http://www.ling.upenn.edu/advice/latex/qtree/) is a tree package designed for linguists.
Qtree's documentation states that
> The front end of _qtree_ reads a tree description written in the familiar (to linguists) bracket notation. 

However, I found this bracket notation confusing.
Furthermore, this package requires a lot of work-around to get it to draw tableau trees.
[Here](https://github.com/cpence/latex-tableaux) is a page that explains how to wrangle qtree to make it work for tableau trees.
Tree packages generally expect each node to be a single line, which is not the case for tableau trees.
It would also be much nicer if users don't have to exit and enter math mode in order to typeset the tree.

WylDSL is much simpler than prooftrees but WylDSL is also more limited in expressiveness, particularly on annotation and tree customization.
Compared to qtree, it has very little boilerplate, no workarounds are necessary since the language was designed for tableau trees.

# Examples
The simplest way to use the language is to only describe a tree.
```
>(A$implies B) $and (B $implies C)$check;
 $not (A $implies C)$check;
 A $implies B$check;
 B $implies C;
 A;
 $not C
 >>$not A;
   $bottom
 >>B
   >>>$not B;
      $bottom
   >>>C;
      $bottom
```
describes

![implies.wyl](../images/implies.png)

A user can also override existing symbols.
```

use ⇒ for $implies instead
>(A$implies B) $and (B $implies C)$check;
 $not (A $implies C)$check;
 A $implies B$check;
 B $implies C;
 A;
 $not C
 >>$not A;
   $bottom
 >>B;
   >>>$not B;
      $bottom
   >>>C;
      $bottom
```
The only difference is the addition of the first line.
This then produces

![new_implies.wyl](../images/new_implies.png)

# Implementation
The language is an external DSL implemented in Python 3.
I chose Python since it has a library for parsing as well as a library for producing DOT code,
using Python seems to be the best way to translates the user's code into DOT then into an image.

The DSL is an external DSL because I wanted to allow users to convey the bare minimum information needed to construct a tableau tree.
Using an internal DSL would require the users to write boilerplate.
The user would probably have to write more code to workaround the syntax of the host language if I used an internal DSL.

The program parses the user's text file using PLY.
The parser reads adjusts symbols as specified by the user (adds new symbols and overrides others) and stores it in a dictionary.
It also returns a list of nodes with the same order as they were specified in the text file.

Given symbols and a description of a tree, the Python script determines the structure of the tree by determining edges between parents and their two children.
The script determines this by the order of the nodes in the list and also the depth of the nodes.
This process takes advantage of the requirement that in a valid tableau tree, nodes must have two children or none.
The program also substitutes symbol keys with the desired symbol.
The program translates this into DOT, using the library [graphviz](http://graphviz.readthedocs.io/en/latest/), and the graphviz Python library runs graphviz to produce the image file.

# Evaluation
The language is very much so a DSL.
It only draws tableau trees.
If a user tries to draw a binary tree, each node must have two children or be a leaf.
So the language cannot be used for the slightly more general problem of rendering binary trees.

The language is simple enough that it's easy to understand.
In user testing, users could quickly learn and translate an image of a tableau tree into the DSL's syntax,
which is the primary goal of the language.
Two users said they preferred this to what they did in CS 81.

Some users would want to use the language for drafting up tableau tree from scratch, instead of translating an already finished sketch of a tree into a digital image.
This might require the language to be able to draw half-finished trees where a node only has one child.

The error message thrown when the program cannot determine the structure of the tree could be made smarter.
The program should be able to guess what the user's error is, maybe specifying the wrong depth or misplacing a node.

I've used some user testing and tried to draw several tableau trees.
User testing gave me positive feedback as well as a better idea of how people would use the language.
It reinforced the decision to use a delimiter to specify newlines as opposed to an actual newline in the program.
The decision was initially a compromise since I could not make whitespace significant in that particular context while making whitespace unimportant elsewhere.
But in user testing, people used whitespace differently to organize their code.
So having the language be whitespace ignorant gives the user freedom, which I hadn't realized users would want, in organizing their code.

I also discovered more scenarios which could cause errors in the language.
Initially, the implementation relied on each node being defined in different lines, since that's how it assigns each node a unique ID.
But users would condense short nodes into one line, which broke the implementation.
Now it uses Python's built-in `id` function to assign unique IDs.

User testing made me realize that line numbers are important for error messages, which perhaps I should have realized from the start.

I have tried to test some trees and graphviz's different rendering styles.
All the trees I've tried to draw have resulted in the expected image.
But I could probably try out more trees.