Watch out, if jekyll version is different than github's you'll get weird results.
```
docker run --rm -v ~/gitrepos/dkmehrmann.github.io:/srv/jekyll -p 4000:4000 -it jekyll/minimal:latest jekyll serve
```