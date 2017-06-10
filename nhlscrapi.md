I really like nhlscrapr for R, and it looks like there is a package for python called [nhlscrapi](http://pythonhosted.org/nhlscrapi/). Unfortunately, the PyPi version doesn't work with Python 3. While working through their example I get the following error:

```
AttributeError: 'dict' object has no attribute 'iteritems'
```

This is clearly a Python 2/3 error, because the `iteritems` method doesn't exist in Python3 (more on this later). I'm going to fix this as well as test out using conda environments and make my first open-source contribution. This post will be very verbose as I want to clearly walk through my workflow, mostly for my own understanding but also to assist any other first-timers that are as frightened by the words "pull request" as I was. 

First, I forked the repo on github and then cloned the forked copy to my machine. I then created a fresh Python 3 conda environment (with the addition of jupyter) using `conda create --name nhl-dev jupyter` and installed an "editable" version of nhlscrapi with `pip install -e ~/gitrepos/nhlscrapi` (after `source activate nhl-dev`). Finally I wrote a simple Python script to run interactive "tests" while I develop which is mainly just the [example](http://pythonhosted.org/nhlscrapi/#usage-example).

<script src="https://gist.github.com/dkmehrmann/d3b66767ffc284c5fe12719caca785ee.js"></script>

 After this slightly annoying bit of overhead, I get to this point (from an interactive iPython session):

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
So I've reproduced the error, and successfully attached my iPython session to my editable pip install (notice the filepaths point to my `gitrepos` directory). I've got the PyCharm IDE fired up and I'm ready to start porting this to Python 3, but lets take a moment to appreciate how nice Python tracebacks are. This is telling me the exact line in the exact file (and the full filepath!) that's causing the error. That's pretty awesome.

Anyway, after changing `iteritems` to `items` in that line, I can now go back into my iPython session and try again but I've found an interesting behavior:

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
conda create --name nhl-dev2 python=2.7 jupyter
source activate dev27
pip install -e ~/gitrepos/nhlscrapi
```

But when I run my test script I notice the Python 3 output is different than the Python 2 output although no error is thrown (the worst kind of error!). 

**What the output should be:**

```
Final         : {'OTT': 3, 'PIT': 2}
Shootout      : {'OTT': 2, 'PIT': 0}
Shots         : {'OTT': 33, 'PIT': 28}
EV Shot Atts  : {'OTT': 39, 'PIT': 36}
Corsi         : {'PIT': 0.48, 'OTT': 0.52}
FW Shot Atts  : {'OTT': 29, 'PIT': 30}
Fenwick       : {'PIT': 0.5084745762711864, 'OTT': 0.4915254237288136}

Refs          : {12: 'Justin St. Pierre', 20: 'Tim Peel'}
Linesman      : {82: 'Ryan Galloway', 76: 'Michel Cormier'}
Coaches
  Home        : DAN BYLSMA
  Away        : PAUL MACLEAN
```

**What I got:**

```
Final         : {'PITTSBURGH PENGUINS': 0, 'OTTAWA SENATORS': 1, "b'PIT": 2, "b'OTT": 2}
Shootout      : {'PITTSBURGH PENGUINS': 0, 'OTTAWA SENATORS': 0, "b'OTT": 2}
Shots         : {'PITTSBURGH PENGUINS': 0, 'OTTAWA SENATORS': 0, "b'OTT": 33, "b'PIT": 28}
EV Shot Atts  : {'PITTSBURGH PENGUINS': 0, 'OTTAWA SENATORS': 0, "b'OTT": 39, "b'PIT": 36}
Corsi         : {'PITTSBURGH PENGUINS': 0.0, 'OTTAWA SENATORS': 0.0, "b'OTT": 0.52, "b'PIT": 0.48}
FW Shot Atts  : {'PITTSBURGH PENGUINS': 0, 'OTTAWA SENATORS': 0, "b'OTT": 29, "b'PIT": 30}
Fenwick       : {'PITTSBURGH PENGUINS': 0.0, 'OTTAWA SENATORS': 0.0, "b'OTT": 0.4915254237288136, "b'PIT": 0.5084745762711864}

Refs          : {20: 'Tim Peel', 12: 'Justin St. Pierre'}
Linesman      : {82: 'Ryan Galloway', 76: 'Michel Cormier'}
Coaches
  Home        : DAN BYLSMA
  Away        : PAUL MACLEAN
```

After scratching my head for a few minutes and reading through the code, I find what I suspect the problem to be. Although the `iteritems` method was used to iterate through dictionaries in one spot in the code, the `items` method is used in far more places. Before moving on to fixing the "problem," lets take a moment to unpack why this is causing strange behavior.

Python 2:

```
(nhl-dev2) andrew@andrew-ThinkPad-Edge-E530:~/work/notebooks$ ipython
Python 2.7.13 |Continuum Analytics, Inc.| (default, Dec 20 2016, 23:09:15) 
Type "copyright", "credits" or "license" for more information.
IPython 5.3.0 -- An enhanced Interactive Python.

In [1]: d = {'this':1, 'is':2, 'a':3, 'dict':100}

In [2]: j = d.items()

In [3]: print(j)
[('this', 1), ('a', 3), ('is', 2), ('dict', 100)]

In [4]: d['another_item'] = 'fleventy_five'

In [5]: print(j)
[('this', 1), ('a', 3), ('is', 2), ('dict', 100)]
```

Python 3:

```
(nhl-dev) andrew@andrew-ThinkPad-Edge-E530:~/work/notebooks$ ipython
Python 3.6.1 |Continuum Analytics, Inc.| (default, May 11 2017, 13:09:58) 
Type 'copyright', 'credits' or 'license' for more information
IPython 6.0.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: d = {'this':1, 'is':2, 'a':3, 'dict':100}

In [2]: j = d.items()

In [3]: print(j)
dict_items([('this', 1), ('is', 2), ('a', 3), ('dict', 100)])

In [4]: d['another_item'] = 'fleventy_five'

In [5]: print(j)
dict_items([('this', 1), ('is', 2), ('a', 3), ('dict', 100), ('another_item', 'fleventy_five')])
```

It turns out that in Python 2, the `items()` method returns a list of tuples of the dictionary items, while in Python 3 it returns a *view* of the dictionary items, meaning if you change the underlying dictionary you change the view, even if you don't explicitly update it. We want to make these calls to `items()` consistent across Python 2 and 3 and behave the same as they did in Python 2, which the package was written for. In other words, we want to ensure each time `items()` is used, a list of tuples is returned whether it is called by Python 2 or 3. According to [this source](http://python-future.org/compatible_idioms.html#dictionaries), one way is to use the `listitems` function from the `future.utils` module. But this would require us to import that module and possible create a dependency issue, so why not just call the `list` function on the views? So I replaced 

```
return ABB.keys()[ABB.values().index(ns)] #Reverse lookup, by value.
```

with

```
return list(ABB.keys())[list(ABB.values()).index(ns)] #Reverse lookup, by value.
```

Now, progress:

**What I got:**

```
Final         : {'PIT': 0, 'OTT': 1, "b'PIT": 2, "b'OTT": 2}
Shootout      : {'PIT': 0, 'OTT': 0, "b'OTT": 2}
Shots         : {'PIT': 0, 'OTT': 0, "b'OTT": 33, "b'PIT": 28}
EV Shot Atts  : {'PIT': 0, 'OTT': 0, "b'OTT": 39, "b'PIT": 36}
Corsi         : {'PIT': 0.0, 'OTT': 0.0, "b'OTT": 0.52, "b'PIT": 0.48}
FW Shot Atts  : {'PIT': 0, 'OTT': 0, "b'OTT": 29, "b'PIT": 30}
Fenwick       : {'PIT': 0.0, 'OTT': 0.0, "b'OTT": 0.4915254237288136, "b'PIT": 0.5084745762711864}

Refs          : {20: 'Tim Peel', 12: 'Justin St. Pierre'}
Linesman      : {82: 'Ryan Galloway', 76: 'Michel Cormier'}
Coaches
  Home        : DAN BYLSMA
  Away        : PAUL MACLEAN
```

There appears to be some weird encoding issue that I don't have the slightest clue how to begin to track down. I think I got lucky with catching the dictionary iteration issue, and I'm starting to lose motivation to read through the entire code base to understand the nuances of how these dictionaries are constructed. Before admitting defeat, I notice the following line:

```
team = self._get_team(play)
```

The grammar here is awesome; the `_get_team` method probably gets the name of the team associated with `play`. So as an ugly fix, I add the following line:

```
team = re.sub("^b'", '', team)
```

I know I've just added `re` as a dependency, but I don't care. It's almost Noon on an 80 degree, sunny Saturday and I'll be damned if I spend all day at my kitchen table reading code. I run my test script, and I can't help but mumble "you're kidding."

**What I got:**

```
Final         : {'PIT': 2, 'OTT': 3}
Shootout      : {'PIT': 0, 'OTT': 2}
Shots         : {'PIT': 28, 'OTT': 33}
EV Shot Atts  : {'PIT': 36, 'OTT': 39}
Corsi         : {'PIT': 0.48, 'OTT': 0.52}
FW Shot Atts  : {'PIT': 30, 'OTT': 29}
Fenwick       : {'PIT': 0.5084745762711864, 'OTT': 0.4915254237288136}

Refs          : {20: 'Tim Peel', 12: 'Justin St. Pierre'}
Linesman      : {82: 'Ryan Galloway', 76: 'Michel Cormier'}
Coaches
  Home        : DAN BYLSMA
  Away        : PAUL MACLEAN
```
I check again using my Python 2 environment, and no issues. I still need to run a couple more tests before submitting a pull request, but it appears I've sloppily achieved what I set out to do. I ported thousands of lines of somebody else's code to Python 3 with a few minor changes.

