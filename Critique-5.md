Critique by: _Daniel Sonner_

I wasn't quite able to get the executable to work, although perhaps it has to do with my python 3 setup... I thought your list of things left to do on the project looked very reasonable. I'm not quite sure which error messages you are referring to but skimming the code the ones I see look reasonable. Looking at [an example program](https://github.com/hmc-cs-rparamastri/tableau-trees/blob/master/example/implies.wyl) I like the design. I have python 3 installed under the python3 command (python just does python2). The error message I get says:

```
Generating LALR tables
Warning! Linebreaks at the end of nodes may not be necessary.
	Node(s) starting at line(s) 9 have trailing linebreaks.
Failed to execute script drawtableau
Traceback (most recent call last):
  File "site-packages/graphviz/backend.py", line 95, in render
  File "subprocess.py", line 560, in call
  File "subprocess.py", line 950, in __init__
  File "subprocess.py", line 1544, in _execute_child
FileNotFoundError: [Errno 2] No such file or directory: 'dot'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "drawtableau.py", line 30, in <module>
  File "drawtableau.py", line 26, in main
  File "semantics.py", line 14, in draw
  File "site-packages/graphviz/files.py", line 146, in render
  File "site-packages/graphviz/backend.py", line 100, in render
RuntimeError: failed to execute ['dot', '-Tpng', '-O', 'out'], make sure the Graphviz executables are on your systems' path
```