# Predicting Unseen Species under Adversarial Edits and Privacy

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/predicting-unseen-species-under-adversarial-edits-and-privacy.html) | [DOI](https://doi.org/10.5281/zenodo.25736553)

How many training observations can an adversary replace before predictions of new species become less accurate?

When a future sample is a fixed multiple greater than one of the training size n, the clean minimax squared error rate survives about √(n/log n) replacements. A predictor based on species frequencies adapts to the unknown edit budget. Matching lower bounds use the transportation distance between count distributions to couple training samples. The results extend to growing extrapolation ratios bounded away from one and to central differential privacy on the edited sample. The rates hold whether discoveries are counted relative to the original or edited list.

Standard problem: the unseen species problem (Good-Toulmin extrapolation, number of new species or distinct elements in a future sample) under adversarial contamination of the training sample and under differential privacy.

Keywords: species discovery, distribution estimation, robustness, analytic continuation
