# Design notebook entry

## Last week's critique

My group pointed out a crucial ambiguity in the syntax using >.
I thought that since a child can never have 1 child, the user would not need to specify which child belongs to which parent.
So my language would not have to enforce indentation.
However, if the tree is unbalanced, this could cause an ambiguity with the following tree
```
        A
       / \
      B   C
     / \
    D   E
```
which would be described as
```
> A
  > B
    > D
    > E
  > C
```
If indentation did not mean anything, this would be equivalent to
```
> A
  > B
  > D
    > E
    > C
```
Which should instead represent
```
        A
       / \
      B   D
         / \
        E   C
```

I have two possible solutions which I discussed with the group. I can enforce indentation or require additional > to specify children. So the original tree would be
```
> A
> > B
> > > D
> > > E
> > C
```

## Description

I am learning PLY.
Prof. Ben suggested that I learn PLY for a different syntax instead of learning PLY while simultaneously writing a parser for my syntax.
So I'm practicing using my piconot syntax.
So far, I am still trying to get the lexer to work.
I have included the code in the repository.
I'm trying to fix an issue where all directions (i.e. N, E, W, S) are being recognized as states instead of directions.
The lexer also tokenizes `#start = stateName` with `#` as an illegal character and `start` as a state name.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I need to figure out PLY so I can write a parser for my syntax.
I should start implementing the process of translating input into DOT, so I should figure out an intermediate representation.

**What questions do you have for your critique partners? How can they best help
you?**

I would appreciate help if somebody has experience in PLY.

For my intermediate representation, I plan to have a list of nodes and a list of tuples which specifies the edges between nodes.
The tuples would contain indices of the nodes in the list.
Do you notice any problems with this IR?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I spent about 2 hours.