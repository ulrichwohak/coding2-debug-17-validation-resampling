# Solutions (instructor key)

`git diff main..solutions` shows every fix. Two defects were seeded into `main`.

## Bug 1 -- Software / impossible dependency pin (`uv sync` fails)

`pyproject.toml` pins `scikit-learn==1.99.0`, which does not exist, so the environment will
not resolve:

```
error: Because there is no version of scikit-learn==1.99.0 ...
```

**Fix:** pin a real version, e.g. `scikit-learn>=1.5.2`, then `uv sync`.

## Bug 2 -- Analytic / training-error model comparison (silent)

The final comparison fits both the linear and polynomial pipelines on the full data and
reports their **training** RMSE. A degree-2 polynomial almost always fits the training data
better, so this wrongly concludes the polynomial model is superior.

**Fix:** compare out-of-sample with `cross_val_score(..., scoring="neg_root_mean_squared_error")`
(as in the lecture), and weigh the fold-to-fold spread and added complexity.
