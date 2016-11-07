# Project plan

## Language evaluation
The language will have accomplished its goal if someone completely new to the language can quickly learn the syntax
and use the language to create tableau trees.
This is a tough to determine since the more I work on the project, the less sense I have on the language's intuitiveness.
I would have to rely on my critique group to evaluate the language's intuitiveness.
At a minimum, using the language should be less cumbersome than drawing a tree using Google Sheets and easier than using a LaTeX package.
But I'm not sure how to more objectively evaluate the design.

A user's code should not result in malformed trees, even if they are drawing a more complex proof.
I would evaluate implementation by writing code for a lot of trees and checking that none of the trees are malformed.
I'm not sure if there's a better way to check implementation than drawing a tree and then trying to draw it using the DSL.

## Implementation plan
**31 Oct - 6 Nov** I plan to spend a week exploring host languages, I've tried out LaTeX and I'm currently learning DOT. 
In this week I will also find features of syntax that I might want to incorporate in my DSL.

**7 - 13 Nov** I will take a week or less to design the ideal syntax, with feedback from my critique group.

**14 - 27 Nov** Then I would take two weeks to implement a parser.
Since I plan on translating code to a typesetting language, I don't expect to need much time on semantics.
Translating the results of the parser to another language should not be too difficult.

## Contingency plan
If I did not have enough time to thoroughly research host languages and the syntax of other DSLs in the domain,
I would still need to stick to schedule and make a somewhat educated choice for host language.

I could be totally wrong and it could be very difficult to translate the DSL's code to another syntax.
I could work around this by finding another language to handle semantics.
I could also make my syntax more similar to the language that handles implementation, such that my syntax provides the language with all the information it needs.

Parsing could also be more challenging than expected.
Like the piconot project, I may need to make compromises from my ideal syntax.

Qtree has some issues with putting adequate space between nodes if the tableau tree is large.
If my language also has this issue, I might just require users to add whitespace in their code.