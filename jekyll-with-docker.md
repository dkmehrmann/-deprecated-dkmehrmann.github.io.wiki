Watch out, if jekyll version is different than github's you'll get weird results.
```
export JEKYLL_VERSION=3.5
docker run --rm -v ~/work/dkmehrmann.github.io:/srv/jekyll -p 4000:4000 -it jekyll/minimal:$JEKYLL_VERSION jekyll serve
```