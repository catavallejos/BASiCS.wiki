This page illustrates the usage of BASiCS based on a built-in data example. This consists of a `SummarizedExperiment` object that already contains all the necessary information. See [here](https://github.com/catavallejos/BASiCS/wiki/Input-preparation) for input preparation instructions.

```{r quick-start-data, results='hide'}
Data <- makeExampleBASiCS_Data()
```

Parameter estimation is performed using the `BASiCS_MCMC` function. Essential parameters for running this algorithm are: 

* `N`: total number of iterations
* `Thin`: length of the thining period (i.e. only every `Thin` iterations will be stored in the output of the `BASiCS_MCMC`)
* `Burn`: length of burn-in period (i.e. the initial `Burn` iterations that will be discarded from the output of the `BASiCS_MCMC`)

If the optional parameter `PrintProgress` is set to `TRUE`, the R console will display the progress of the MCMC algorithm. For other optional parameters refer to `help(BASiCS_MCMC)`. 

```{r quick-start-MCMC, results='hide'}
Chain <- BASiCS_MCMC(Data = Data, N = 20000, Thin = 20, Burn = 10000, 
                     PrintProgress = FALSE)
```