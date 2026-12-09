# CodeRefinery workshop webpage

This repository is set up from our template to set up webpages for CodeRefinery
workshops.


## Quick reference

- Main planning document is google sheet (with the organizers)



### Previewing changes locally

This template is based on the [Zola](https://www.getzola.org/) static site engine, 
and uses [uikit](https://github.com/uikit/uikit) for CSS.

To install Zola, follow:
- https://www.getzola.org/documentation/getting-started/installation/
- https://snapcraft.io/zola can be used for system that are not supported by default
- But you can also download the binary directly from [here](https://github.com/getzola/zola/releases)

Check that Zola is installed with `$ zola --version`.

To preview your changes locally, use:
```bash
$ zola serve --open
```
