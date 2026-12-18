# NASA engine remaining-life prediction

This project predicts how many cycles a jet engine has left before it fails, using its sensor readings. The data is NASA's C-MAPSS simulation, subset FD001.

## Results

These are scored on NASA's official test set of **100 engines the model never saw**. Each engine is scored at its last recorded cycle.

| Model | RMSE (cycles) |
|---|---|
| Baseline: predict the average remaining life | 43.1 |
| **Random forest** | **18.3** |

The random forest more than halves the error of the baseline.

## How it works

1. **Load data.** The training data covers 100 engines run until they fail (20,631 rows). There are 3 operating settings and 21 sensors.
2. **Drop constant columns.** Seven columns never change in FD001 (`op3`, `s1`, `s5`, `s10`, `s16`, `s18`, `s19`), so they carry no signal.
3. **Build the target.** Remaining useful life (RUL) is each engine's final cycle minus its current cycle.
4. **Cap the target at 125 cycles.** Early in an engine's life, wear isn't visible in the sensors yet, so the model can't tell 300 cycles left from 200. Capping is a common approach on this dataset.
5. **Train** a random forest (100 trees) on the 14 sensors that do change.
6. **Test** on the last cycle of each test engine against NASA's true remaining life (`RUL_FD001.txt`).

The notebook also explores the data: the spread of engine lifetimes (128 to 362 cycles), how each sensor correlates with remaining life, and smoothing of sensor readings.

## Run it

Download the C-MAPSS turbofan data from NASA's Prognostics Data Repository. Put `train_FD001.txt`, `test_FD001.txt` and `RUL_FD001.txt` next to the notebook, then run it top to bottom.

```
pip install pandas matplotlib scikit-learn
```

## Limitations

- **The baseline is simple.** It always predicts the training set's average remaining life. Published models on FD001 get lower RMSE than 18.3, often around 11–13.
- **No time-window features.** The model sees one cycle at a time, not the trend over recent cycles. The notebook tries smoothing one sensor but doesn't use it in the model.
- **Only one data subset.** FD001 has a single operating condition and a single failure mode. The other subsets (FD002–FD004) are harder.
- **No tuning or cross-validation.** The scores come from one fit with default settings.
