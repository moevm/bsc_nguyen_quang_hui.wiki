With different combination of features
| Features | Precision | Recall | F1 | Accuracy |
| --- | --- | --- | --- | --- |
| PL+TF+FA          | 0.1475 | 0.8101 | 0.2495 | 0.9371 |
| PL+TF+FA+DF       | 0.1336 | **0.8258** | 0.2301 | 0.9289 |
| PL+TF+FA+CS       | 0.3439 | 0.6537 | 0.4507 | 0.9795 |
| PL+TF+FA+DF+CS    | **0.3608** | 0.6526 | **0.4647** | **0.9805** |

From Table 1 we can see that the result with CS is higher than without it. 
Take a look at the result for articles, processed with and without DF: ("sample_result_450x3/" and "sample_result_450x3_tdidf/")
The results processed with DF parameter seems better, without short/common words.

With different number of layers and neurons in the network using all features
| Neuron per layer | Hidden layers | Precision | Recall | F1 | Accuracy |
| --- | --- | --- | --- | --- | --- |
| 250 | 3 | 0.20 | 0.73 | * | 0.9* |
| 350 | 3 | 0.25 | 0.70 | * | 0.9* |
| 450 | 3 | 0.36 | 0.65 | * | 0.9* |
| 450 | 5 | 0.46 | 0.60 | * | 0.9* |
| 800 | 3 | 0.51 | 0.60 | * | 0.9* |
| 800 | 4 | 0.59 | 0.54 | * | 0.9* |
| 800 | 5 | 0.59 | 0.52 | * | 0.9* |

With increasing number of neurons per layer and number of layers, the recall value decrease but the precision increase. Meaning the criteria is more strict. Considering the Recall should not be too low, the result at 450 neurons per layers, 3 layers was chosen.

TODO: try using different sentence embedding model