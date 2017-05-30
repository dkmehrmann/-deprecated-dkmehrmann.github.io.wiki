I really like nhlscrapr for R, and it looks like there is a package for python called [nhlscrapi](http://pythonhosted.org/nhlscrapi/). Unfortunately, the PyPi version doesn't work with Python 3. While working through their example I get the following error:

```
AttributeError: 'dict' object has no attribute 'iteritems'
```

This is clearly a Python 2/3 error, so I'm going to fix this as well as test out using conda environments. First, I forked the repo on github and then cloned the forked copy to my machine. I then created a fresh conda environment (with the addition of jupyter) using `conda create --name nhl-dev jupyter` and installed an "editable" version of nhlscrapi with `pip install -e ~/gitrepos/nhlscrapi` (after `source activate nhl-dev`). Finally I fired up a Jupyter Notebook to run interactive "tests" while I develop. After this slightly annoying bit of overhead, I get to this point:

```
AttributeError             Traceback (most recent call last)
<ipython-input-4-29478a448bc4> in <module>()
----> 1 game.cum_stats

/home/andrew/gitrepos/nhlscrapi/nhlscrapi/games/game.py in cum_stats(self)
    209         :rtype: dict passed to ctor, values are type
    210         """
--> 211         return self.play_by_play.compute_stats()
    212 
    213 

/home/andrew/gitrepos/nhlscrapi/nhlscrapi/games/playbyplay.py in compute_stats(self)
     97                 self.__wrapped_plays.append(p)
     98                 if self.cum_stats:
---> 99                     self.__process(p, self.cum_stats, 'update')
    100                 self.__have_stats = True
    101 

/home/andrew/gitrepos/nhlscrapi/nhlscrapi/games/playbyplay.py in __process(self, play, d, meth)
    103 
    104     def __process(self, play, d, meth):
--> 105         for name, m in d.iteritems():
    106             getattr(m, meth)(play)
    107 

AttributeError: 'dict' object has no attribute 'iteritems'
```
So I've reproduced the error, and successfully attached my Jupyter session to my editable pip install (notice the filepaths point to my `gitrepos` directory). I've got the PyCharm IDE fired up and I'm ready to start porting this to Python 3, but lets take a moment to appreciate how nice Python tracebacks are. This is telling me the exact line in the exact file (and the full filepath!) that's causing the error. That's pretty awesome.

Anyway, after changing `iteritems` to `items`, I can now go back into my Jupyter session and try again but I've found an interesting behavior:

```
/home/andrew/gitrepos/nhlscrapi/nhlscrapi/games/playbyplay.py in __process(self, play, d, meth)
    103 
    104     def __process(self, play, d, meth):
--> 105         for name, m in d.items():
    106             getattr(m, meth)(play)
    107 

AttributeError: 'dict' object has no attribute 'iteritems'
```

Whatever method is throwing the error is still throwing the same error, but the traceback points to a line that clearly doesn't use the `iteritems` method. Even if I re-import the module I still get the same problem. It's only after I restarted the iPython kernel that my changes actually took effect in the code. After replacing some other instances of iteritems with items, I've got the example running.

At this point, I've gotten this running with Python 3. But if I want to actually send a pull request, I need to make sure it still runs with Python 2. To do this, I'm going to create a second environment, nhl-dev2.

```
conda create --name dev27 python=2.7 jupyter
source activate dev27
pip install -e ~/gitrepos/nhlscrapi
```

But now I notice the Python 3 output is different because of the way dictionaries are iterated in Python 2 vs. 3.
