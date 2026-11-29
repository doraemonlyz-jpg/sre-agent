# Calibration report -- 2026-11-29

## Summary

- Fitted on **n=1436** pairs.
- ECE: **0.067 -> 0.006** (+6.0pp on the training set)
- Brier: **0.208 -> 0.200** (+0.008)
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
| [0.60, 0.70) | 318 |     0.665 |        0.667 | -0.1pp |
| [0.70, 0.80) | 427 |     0.750 |        0.733 | +1.7pp |
| [0.80, 0.90) | 426 |     0.841 |        0.725 | +11.6pp |
| [0.90, 1.00) | 201 |     0.923 |        0.781 | +14.1pp |

## Reliability diagram (after applying fitted calibrator)

| bin           |   N | mean_pred | frac_correct | gap |
|---------------|-----|-----------|--------------|-----|
| [0.00, 0.10) |   0 |       --- |          --- |  -- |
| [0.10, 0.20) |   0 |       --- |          --- |  -- |
| [0.20, 0.30) |   0 |       --- |          --- |  -- |
| [0.30, 0.40) |   0 |       --- |          --- |  -- |
| [0.40, 0.50) |   0 |       --- |          --- |  -- |
| [0.50, 0.60) |   7 |     0.600 |        0.571 | +2.9pp |
| [0.60, 0.70) | 575 |     0.685 |        0.690 | -0.5pp |
| [0.70, 0.80) | 764 |     0.740 |        0.740 | +0.1pp |
| [0.80, 0.90) |  73 |     0.826 |        0.795 | +3.2pp |
| [0.90, 1.00) |  17 |     1.000 |        0.824 | +17.6pp |

## Fitted breakpoints

```
raw=0.550  ->  calibrated=0.600
raw=0.557  ->  calibrated=0.667
raw=0.644  ->  calibrated=0.677
raw=0.697  ->  calibrated=0.690
raw=0.734  ->  calibrated=0.693
raw=0.811  ->  calibrated=0.739
raw=0.871  ->  calibrated=0.750
raw=0.887  ->  calibrated=0.754
raw=0.913  ->  calibrated=0.778
raw=0.937  ->  calibrated=0.814
raw=0.950  ->  calibrated=1.000
raw=0.970  ->  calibrated=1.000
raw=0.980  ->  calibrated=1.000
```

## Decision

- **Propose update?** `True`
- Current live ECE: `0.067`
- New candidate ECE: `0.006`
- ECE drop: `+0.060` (threshold for propose: `0.030`)
- Reason: new ECE 0.006 beats current 0.067 by +0.060
