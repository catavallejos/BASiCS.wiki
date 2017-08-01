Here, we summarise the installation errors that have been reported for BASiCS. If you encounter any other issues, please let us know so that we can update this information. 

## `gfortran` error

If you are unable to install BASiCS in a Mac OS X system, [you might require an additional gfortran library.](http://thecoatlessprofessor.com/programming/rcpp-rcpparmadillo-and-os-x-mavericks-lgfortran-and-lquadmath-error/) 

- If you are running R versions 3.0.0 - R 3.3.0, this can be installed in the Mac terminal using the following command:

```{}
curl -O http://r.research.att.com/libs/gfortran-4.8.2-darwin13.tar.bz2
sudo tar fvxz gfortran-4.8.2-darwin13.tar.bz2 -C /
```

- If you are running R 3.4.0, you should install the official gfortran 6.1.0 binary for OS X El Capitan (10.11) from [here](https://gcc.gnu.org/wiki/GFortranBinaries). 

## `pandoc` error

If you are not using RStudio, you might need to manually install `pandoc` in order to create the vignette provided for BASiCS

## Other reported issues

Additional installation issues/solutions:

- [Issue 9](https://github.com/catavallejos/BASiCS/issues/9)