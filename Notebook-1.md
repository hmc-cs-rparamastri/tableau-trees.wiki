# Design notebook entry

## Last week's critique

It's good to hear that other people agree that this is a project that would be useful to them, based on Daniel's critique.

From the critique in class, it was recommended to me that I ask people to compare my DSL with other DSLs in the domain, which I think is a great idea for evaluation.

The group helped me decide between using a special character to invoke a command, like LaTeX's backslash, and reserving characters such as ^ or & to mean 'and'.
It seems like people would not mind if I reserve some characters for this, but there would be some symbols such as 'for all' that would not translate as easily into a special character.
The compromise recommended to me was to have these special characters as syntactic sugar for some symbols.
I also plan to allow users to type in unicode.

Jon also pointed out that there are more esoteric symbols that a user might want to be available, such as nand and xor.

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

### Design
I know that I want a syntax that somehow reflect the structure of the tree, unlike DOT syntax where the structure is not apparent.
After reading the documentation for LaTeX packages for trees, I decided that each node and its subtrees would be grouped by square brackets, similar to most of the packages I researched. 
So for drawing
**TODO:** insert tree.
the code would be
```
[
  (A $implies C)$and (B $implies C) $check
  $not ((A $or B) $implies C) $check
  A $implies C
  B $implies C
  A $or B $check
  $not C
  [
    A
    [
      C
      $bottom
    ]
    [
      $not A
      $bottom
    ]
  ]
  [
    B
    [
      C
      $bottom
    ]
    [
      $not B
      $bottom 
    ]
  ]
]
```
However, the amount of square brackets seem excessive, especially when each bracket has its own line.
I think the brackets are only necessary for distinguishing one child node from the next, since nodes are usually more than one line long.
To do this, but without the clutter of brackets, I designed an alternative syntax
```
> (A $implies C) $and (B $implies C) $check
  $not ((A $or B) $implies C) $check
  A $implies C
  B $implies C
  A $or B $check  // some comment here
  $not C
  > A
    > C
      $bottom
    > $not A
      $bottom
  > B
    > C
      $bottom
    > $not B
      $bottom
```
So > would denote that the line is the beginning of the next node, not a continuation of the previous node.

I considered how users would specify their own commands
```
Use ! for $not
Use ✔ for $check
Use &#10005; for $bottom
```
The basic idea is that they can use unicode or HTML values to specify their symbols.
But I really don't like how this syntax looks right now.
I think it should be defined as `[command] is [symbol]` instead of the other way around.
I don't know about using the words "Use" and "for" either.
I also realize that it's better design to enforce that the user specify that they are overriding default values if they are overriding instead of defining a new command.

### Implementation

I've been drawing some trees using the Python graphviz package.
I managed to replicate some tableau trees I drew for CS 81.
**TODO:** insert tree image
The package handles unicode characters, so I don't need to take an extra step to accept unicode input.
The font doesn't look very good, but that's not a very high priority.
Ideally, the first line of nodes with the same parent should be on the same level.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I need to pick which syntax I will implement (use [] or >).
I think I'm set on using the Python graphviz package, but I should test it further and gain more familiarity with it.
For example, I should figure out whether I can make the first lines of nodes with the same parent line up.

Most importantly, I need to design the syntax for defining your own commands for symbols.

**What questions do you have for your critique partners? How can they best help
you?**

I'm not sure about $ as the special character for commands.
I'm using $ as a placeholder for now since there must be some pun involving money and trees here.
I might want to avoid backslash as I'm not planning on being consistent with LaTeX's `\lnot` instead of `\not`, `\lor` instead of `\or`, etc.
I want to hear thoughts about what character would be preferable.

How would you want to specify your own commands?

Do you foresee any issues with the syntax that uses > instead of brackets?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

About 2.5 hours.