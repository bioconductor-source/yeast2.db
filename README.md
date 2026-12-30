# yeast2.db

> **This is a placeholder repository.** It does not contain the source code
> of the *yeast2.db* package.

*yeast2.db* is a legacy Bioconductor annotation package. Rather than being
maintained in a version-controlled source repository, it was contributed to
Bioconductor as a large, pre-built source tarball. The contents of that
tarball have not been extracted into this repository, so the package source
is not available here at this time.

The package itself remains fully available from Bioconductor:

- Package page: <https://bioconductor.org/packages/yeast2.db>
- Source tarball (Bioconductor devel, version 3.13.0):
  <https://bioconductor.org/packages/devel/data/annotation/src/contrib/yeast2.db_3.13.0.tar.gz>

To install it:

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("yeast2.db")
```

## Contents of this repository

- `README.md`: this file.
- `pkg_info.json`: the package name, version, maintainer and tarball
  location, recorded
  from the Bioconductor devel annotation VIEWS file when this repository was created.

This repository reserves the name *yeast2.db* in the `bioconductor-source` organization. Its
contents may be replaced by updated information or the package source in the future.
