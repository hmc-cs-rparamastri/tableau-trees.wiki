Critique by: Daniel Sonner

We talked in class a bit about the use of the ;.  To me it would make sense to use the ; to indicate to the parser the end of a line of code and to use something like a \n to indicate that the user wants a newline (as opposed to having the ; indicate that the user wants a newline). 

Another type of unbalanced tree would be one with a whole lot of and statements I think, like towards the beginning of predicate logic where the "tree" is essentially a vertical pillar. For this type of unbalanced tree I think it is also useful to annotate which lines were used from the lines above -- I assume the user can manually input line numbers and say which lines are used so it seems like this is covered by the language.  

The method you give for running your program seems pretty convenient and easy to me, although I wonder how it would feel to a user who is not very comfortable using a shell. I suspect that perhaps you could write a script to run the command for them that will just give them a GUI pop up prompting them to enter the path to the file they want to run (would be cool if they could drag and drop but that sounds hard...).