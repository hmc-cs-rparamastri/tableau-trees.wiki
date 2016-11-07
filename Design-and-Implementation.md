# Language design and implementation overview
## Language design
The user writes some text to a file.
They would use a command line interface (probably using a Python script) to run a program that parses the file and outputs an image file.
After parsing the user's code, the program would translate this into DOT code.
Then, graphviz would handle the computation of reading the DOT code and producing the image of the tree.
So the language's computational model is data interpretation.

The main data structure in the DSL is the tableau tree.
It feels a little ridiculous to call the tree a data structure since I expect most users' code would constitute of only the tree.
The user describes the tree, but they do not manipulate this data anytime after creating it.

The commands for logic symbols are basic data structures.
They have a default value, but users can set them to their own symbols.
The user can also define their own commands.
Then their tree would use the symbols they defined.

I don't think there are any control structures in the DSL.

The user's syntax errors would be communicated through them via the command line interface.
Compile-time errors, such as using an undefined symbol, would be communicated the same way.
Errors in typesetting the tree, would result in malformed trees.
I'm not sure how to communicate these errors, other than having the user look at their tree and figure out the bug in their code.

I plan on giving helpful error messages, but I'm not sure what other tool support I would provide.
As a stretch goal, I could design a development environment, but that feels a bit much for what's supposed to be a simple typesetting tool.

There are plenty of DSLs for typesetting graphs and trees, including [tableau trees](www.logicmatters.net/latex-for-logicians/trees/).
My DSL will use DOT/graphviz, a DSL for drawing graphs.
Generally, the DSLs for drawing trees in LaTeX have complicated syntax, users would have to learn LaTeX to use them, and also quite a bit of boilerplate code to get the tex file to compile.
Graphviz is an easier language, but since it is for drawing graphs its syntax does not reflect the structure of a tree.

## Example computations
Parsing the syntax, the program stores what nodes and edges the user specifies.
Then it uses the [graphviz](https://github.com/xflr6/graphviz) Python package to translate this to DOT and draw a tree.

For example, the user wants to draw a simple tree that has 'A∨B' which then branches to a node 'A' and a node 'B'. Then, using the graphviz package, the program would have to make the computation
```Python
g = Graph(format='png')

g.node('n1', 'A∨B')
g.node('n2', 'A')
g.node('n3', 'B')

g.edge('n1', 'n2')
g.edge('n1', 'n3')

g.render('out')
```

If the user uses a command, say `\or` produces ∨, the program would have to go through another step of translating `\or` to the symbol before it produces the code above.
Similarly, line breaks within nodes would have to be translated to `\n` or `<br/>` in graphviz's HTML mode.

If in addition to using commands for symbols, the user specifies their own symbols.
For example using HTML or unicode values to specify their symbol.
The program would have to be able to replace the commands with these symbols.

## Language implementation
The language will be an external DSL.
I wanted to use an existing tool to actually draw the tree, as this is a lot of work for semantics.
I found a bunch of LaTeX packages and graphviz for handling semantics.
Writing an internal DSL in LaTeX has the benefit that users will be able to incorporate their code in a larger TeX document.
However, this makes the language harder to use for people who simply want an image of a tree.
Graphviz has a limited expressiveness, and I'm not sure I can write my own syntax within graphviz.
So for simplicity and the freedom to implement my own syntax, the language will be an external DSL.

I'll use Python as a host language.
I'm familiar with Python and it probably has a good parsing library.
A big reason why I chose Python is the graphviz package, it seems to be the best way to interact with graphviz.

The user can run a Python script which will handle parsing, translating into DOT, as well as producing the image.