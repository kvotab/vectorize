# Vectorize

Turn a drawing, scan, photograph or logo into a smooth SVG in the browser:
drop, paste or link an image and tune the smoothing, the line weight and the
curves while you watch. Trace everything dark, only the black lines of a
coloured cartoon, light lines on a dark ground, or every colour, a shape for
each. Uneven light is evened out, a photographed sheet of paper is put
straight, and a part of the picture can be cut out. In the vector, take parts
out, erase, draw what is missing, and change a colour or leave it out. Save it
as SVG, PNG, PDF or DXF at the size you want, print it, or make a poster over
many sheets of paper. Nothing is uploaded.

**On the web:** <https://kvotab.se/vectorize.html>

This repository holds Vectorize on its own: the page `vectorize.html` and its
folder `vectorize/`, with the files of the site that they use, at the same
paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/vectorize.html>.
[vectorize/README.md](vectorize/README.md) says more: what is in the folder,
and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
