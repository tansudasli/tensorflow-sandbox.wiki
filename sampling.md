sampling is about: 

  - understanding the population characteristic
  - controlling randomness, bias, cost, time and representativeness
  - repeating experiment (which is costly) vs bootstrapping (resampling the samples, and get a distribution, then calculate some stats)
  - cross validation is kind of bootstrapping


dividing to N-1 instead N? 
 - sample ν is always smaller than the population ν. So to compensate the gap, divide N-1

```
 sampling in two main areas  
 
 population    | data gathering
 ML            | train-test split
```

```
sampling techniques

   random      |  
   convenient  | easy picks    
   clustering  | then, random picks | grouping and selecting only from some clusters !
   strata      | then, random picks | grouping and selecting from all stratum !
```
