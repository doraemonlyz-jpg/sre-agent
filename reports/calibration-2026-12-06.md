# Calibration report -- 2026-12-06

## Summary

- Fitted on **n=1432** pairs.
- ECE: **0.067 -> 0.015** (+5.2pp on the training set)
- Brier: **0.208 -> 0.202** (+0.006)
- Source: `/home/runner/work/sre-agent/sre-agent/.feedback-ci`

## Reliability diagram (before)

| bin           |   N | mean_pred | frac_correct | gap |
|---------------|-----|-----------|--------------|-----|
| [0.00, 0.10) |   0 |       --- |          --- |  -- |
| [0.10, 0.20) |   0 |       --- |          --- |  -- |
| [0.20, 0.30) |   0 |       --- |          --- |  -- |
| [0.30, 0.40) |   0 |       --- |          --- |  -- |
| [0.40, 0.50) |   0 |       --- |          --- |  -- |
| [0.50, 0.60) |  64 |     0.575 |        0.734 | -15.9pp |
| [0.60, 0.70) | 320 |     0.665 |        0.666 | -0.0pp |
| [0.70, 0.80) | 424 |     0.750 |        0.731 | +1.9pp |
| [0.80, 0.90) | 424 |     0.842 |        0.724 | +11.7pp |
| [0.90, 1.00) | 200 |     0.923 |        0.780 | +14.3pp |

## Reliability diagram (after applying fitted calibrator)

| bin           |   N | mean_pred | frac_correct | gap |
|---------------|-----|-----------|--------------|-----|
| [0.00, 0.10) |   0 |       --- |          --- |  -- |
| [0.10, 0.20) |   0 |       --- |          --- |  -- |
| [0.20, 0.30) |   0 |       --- |          --- |  -- |
| [0.30, 0.40) |   0 |       --- |          --- |  -- |
| [0.40, 0.50) |   0 |       --- |          --- |  -- |
| [0.50, 0.60) |  64 |     0.544 |        0.734 | -19.0pp |
| [0.60, 0.70) | 599 |     0.681 |        0.676 | +0.5pp |
| [0.70, 0.80) | 720 |     0.746 |        0.751 | -0.5pp |
| [0.80, 0.90) |  32 |     0.802 |        0.812 | -1.1pp |
| [0.90, 1.00) |  17 |     1.000 |        0.824 | +17.6pp |

## Fitted breakpoints

```
raw=0.550  ->  calibrated=0.500
raw=0.650  ->  calibrated=0.674
raw=0.733  ->  calibrated=0.694
raw=0.768  ->  calibrated=0.700
raw=0.815  ->  calibrated=0.741
raw=0.881  ->  calibrated=0.762
raw=0.907  ->  calibrated=0.767
raw=0.924  ->  calibrated=0.786
raw=0.931  ->  calibrated=0.788
raw=0.942  ->  calibrated=0.806
raw=0.950  ->  calibrated=1.000
raw=0.970  ->  calibrated=1.000
raw=0.980  ->  calibrated=1.000
```

## Decision

- **Propose update?** `True`
- Current live ECE: `0.067`
- New candidate ECE: `0.015`
- ECE drop: `+0.052` (threshold for propose: `0.030`)
- Reason: new ECE 0.015 beats current 0.067 by +0.052
