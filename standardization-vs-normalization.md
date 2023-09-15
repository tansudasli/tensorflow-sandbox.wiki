Both are _feature scaling_ concepts.

- all of them are _preprocessing_ steps
- standardization does not change the distribution!

```
                                   scaling     
       gradient calculations  |   mandatory      | linear r, logistic r., neural n., deep l.
 distance based calculations  |    no-need       | tree, ensemble models, k-means ...
 
         neural networks, dl  |  Normalization   | cause model expects normalized values!
    linear, logistic r., svm  |  Standardization 
```

Standardization types:
- standard_scaler (μ=0, σ=1)
- minmax_scaler (min=0, max=1)