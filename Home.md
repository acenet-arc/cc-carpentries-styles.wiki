# What is this style

This style is based on the original [Styles for The Carpentries lessons.](https://github.com/carpentries/styles)
with added branding for [Compute Canada](https://www.computecanada.ca/), [ACENET](https://www.ace-net.ca/) and the
[Compute Canada Molecular Modelling and Simulation Team](https://docs.computecanada.ca/wiki/Biomolecular_simulation).

# How to Use this Style

* Just follow the steps explained on: <https://carpentries.github.io/lesson-example/> :
  1.  Create a new lesson by using GitHub Import, *not* by forking.
  2.  Run `bin/lesson_initialize.py` *once* in a new lesson repository to set up standard files.
  3.  Run `make lesson-check` to check that the lesson is formatted correctly.
  4.  Put lesson episodes in `_episodes` (or `_episodes_rmd` if you are writing in RMarkdown).
  5.  Run `make serve` to preview the lesson website locally.
  6.  Do *not* commit the generated HTML files in the `_site` directory.
  7.  Style blocks and code samples by putting `{: .stylename}` on a newline *after* the block or
      code.
  8.  Put solutions inside challenges using nested blockquotes.
  9.  File issues and template fixes in the [styles repository][styles],
      and enhancements to this documentation in this one.
* To access the customizations: in `_config.yml` set the value for`carpentry:` to:
  * `"an"` for ACENET branding
  * `"cc"` for Compute Canada branding
  * `"bst"` for CC Molecular Modelling and Simulation Team branding (formerly Biomolecular Simulation Team).
* As this repository shares a history with the official carpentries styles, we can merge their changes into this repo every now and then.
* As all lessons that are derived from this style also pertain the common history, we can merge the changes into the lessons.