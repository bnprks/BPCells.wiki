# Dev environment setup (specific for linux / WSL)

Purpose: Make it faster to re-build + test BPCells, and make it faster to install + test other packages

1. Install R and BPCells

2. Set up `~/.R/Makevars` to support faster build times

   - Install `ccache` and `mold` (generally available through package managers like apt). ccache caches compilation outputs to speed up repeated compiles of identical input files. mold is a fast, parallelized linker that greatly speeds up the final linking step in compilation

   - These flags will make you default to using mold + ccache and default to parallel compilation with 12 cores.

   - (`-fuse-ld=mold` only works on clang and gcc 12.1.0 and newer according to the [mold docs](https://github.com/rui314/mold?tab=readme-ov-file#how-to-use). If your gcc is older either upgrade or install clang)

   - Add to your `~/.R/Makevars` file:

   - ```
     LDFLAGS=-fuse-ld=mold 
     CC=ccache gcc 
     CXX=ccache g++
     MAKEFLAGS=--jobs=12
     ```

3. Set up R to install binary packages from Posit package manager [link](https://packagemanager.posit.co/client/#/repos/cran/setup)

   - Add to your `~/.Rprofile` file:

   - ```R
     options(BioC_mirror = "https://packagemanager.posit.co/bioconductor")
     options(BIOCONDUCTOR_CONFIG_FILE = "https://packagemanager.posit.co/bioconductor/config.yaml")
     
     options(repos = c(CRAN = "https://packagemanager.posit.co/cran/__linux__/noble/latest"))
     options(
       HTTPUserAgent = sprintf(
           "R/%s R (%s)",
           getRversion(),
           paste(getRversion(), R.version["platform"], R.version["arch"], R.version["os"])
         )
     )
     ```

4. When you need an equivalent of python's `virtualenv`, use the `renv` package ([link](https://rstudio.github.io/renv/articles/renv.html)). It will set up an isolated set of R package installs for all R sessions started within the folder.


# Generating the documentation site

Getting started:
1. Install [pkgdown](https://pkgdown.r-lib.org/) `install.packages("pkgdown")`
2. (optional) To be able to update the github pages branch, from your local BPCells checkout, run `git worktree add r/docs docs-html`. This will make a folder at `r/docs` that tracks the `docs-html` branch. The git worktree feature basically lets you have two simultaneous checkouts of different branches on your computer ([main docs link](https://git-scm.com/docs/git-worktree))
3. In the `r/` folder, run `devtools::document()` to generate the `man/*.Rd` files that pkgdown uses as inputs
4. Run a `pkgdown` function to re-generate the relevant part of the website:
   - `pkgdown::build_reference()` for the function reference
   - `pkgdown::build_news()` for the news 
   - `pkgdown::build_home()` for home page
   - `pkgdown::build_site()` to build everything from scratch (a bit slow as it will re-run the tutorial vignettes)
5. View the generated website by opening up `r/docs/index.html`  in your web browser

Other items to know:

- If you added a new function, be sure to list it in `r/pkgdown/_pkgdown.yml` in the desired section + position
  - This file also has many other configuration options for site setup. Search the pkgdown docs or github issues to find relevant options to adjust as needed
- If you are updating function docs, always run `devtools::document()` first, or else `pkgdown::build_reference()` will not have your updated contents
- If you commit and push to the `docs-html` branch, the docs website will update within seconds/minutes. Just commit from within the `r/docs` folder if you're using the suggested worktree setup