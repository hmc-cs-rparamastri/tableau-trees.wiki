# Design notebook entry

## Last week's critique

During the prototype testing, the group wanted to use `->`, which is not possible in the language as `>` is a reserved character.
I don't think people should use `->` for the implies symbol, especially when there is already an implies symbol that is an actual arrow instead of `->`.
But I realize that people may want to use `>` for statements like `A > B`.
So I may need to find a new reserved character.
But maybe some fancy footwork with the regexes could allow me to keep the same reserved character and allow symbols containing `>`.

They brought up that having the language be whitespace ignorant would be convenient.
I agree with that, people should be able to organize whitespace their way.
Conveniently, being whitespace ignorant makes it easier to write the parser as well.

Daniel mentioned that users may use the language for two purposes: translating a tree they have drawn already or drawing the tree as they work out the proof.
I have been designing the language with the former in mind, I might need to make it friendlier for the latter purpose.

## Description

I got most of the language working!
Users can now render a tableau tree with a predefined set of logic symbols.
The language is now completely whitespace ignorant, a delimiter is used to signify newlines.
This is both due to difficulties in writing a parser and from feedback.
You can render a tree by cloning the repository and running
```
python drawtableau.py example/implies.in
```
which would draw

[[images/implies.png]]

I also did some user testing.
This had overall positive results.
It was interesting to see how others would use the language.
I also realized that error messages need to be more helpful.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

The most pressing issue now is implementing user-defined symbols.
I also need to figure out how to package the project so that it's easy for users to acquire and run.

**What questions do you have for your critique partners? How can they best help
you?**

I would appreciate suggestions for weird trees, previously Jon suggested a chain of implies which would create a very unbalanced tree.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

About 8 hours.