Dev environment setup (specific for linux / WSL)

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