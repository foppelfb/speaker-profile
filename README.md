# foppel.de

Static speaker profile for Frank Berger. Plain HTML and CSS, no build step.

- `index.html`: the speaker page
- `imprint/`, `privacy/`: legal pages (German with English version)
- `images/`: web-sized photos. T3DD photos: Markus Luigs/TYPO3
- `_original/`: the page as it was before the rebuild (do not deploy)

## Deploy

Only the `foppel.de/` folder on the server is in scope:

```
sftp frankberge@kanrinin.de
put index.html foppel.de/index.html
put imprint/index.html foppel.de/imprint/index.html
put privacy/index.html foppel.de/privacy/index.html
put images/*.jpg foppel.de/images/
```

`images/t3dd25-2.jpg`, `t3dd25-3.jpg` and `serbia-2.jpg` are currently unused.
