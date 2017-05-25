I really like nhlscrapr for R, and it looks like there is a package for python called [nhlscrapi](http://pythonhosted.org/nhlscrapi/). Unfortunately, the PyPi version doesn't work with Python 3 (although the example is written in Python 3...strange). While working through their example I get the following error:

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
So I've reproduced the error, and successfully attached my Jupyter session to my editable pip install (notice the filepaths point to my `gitrepos` directory).