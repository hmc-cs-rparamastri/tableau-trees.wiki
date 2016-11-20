Critique by: Daniel Sonner

For you reference this was how we ended up writing the tree during the in class activity:
```
use -> for $implies
use √ for $check instead

>
$forall($existsyL(x,y)$implies$forallzL(z,x))
$existsy$existszL(y,z) $check
$not$forallx$forallyL(y,x) $check
$exists x $not $forall L(y, x) $check
...
$exists y L(a,y) $implies $forall z L(z,a)

	>>
	$not $exits L(a,y)
	...
	$exists y L(c,y) $implies $forall z L(z,c)

		>>>
		$not $exists y L(c,y)

		>>>
		$forall z L(z,c)

	>>
	$forall z L(z,a)

	$existsy
	$exists y
```
One thing that came up was that I would like a feature to allow me to shorten the keywords like $check. Perhaps writing something like alias $c with $check or some other syntax that you think would be appropriate.  Another interesting thought I had was that the way I'd like to write a tableau might determine on whether I am working out the tableau on the computer or whether I am looking at an already written out tableau and trying to convert it to a computer programmed version of the tableau.  When working out the tableau I would probably be happy to do nice indentation and write out full symbols, but if I am copying a tableau from paper to the computer I would probably just like to type it as fast as possible (and perhaps want to ignore whitespace and have shortcuts for the symbols.

Sadly I know nothing about PLY so can't help you there :(