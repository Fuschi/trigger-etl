# Sensor corrections and calibration status

Evidence: supplier correspondence (24 and 29 September 2026, MyAir calibration
thread), TRIGGER data profiling and clinical feedback (December 2026).
The [device reference](devices.md) describes hardware and nominal units;
[tidy cleaning](tidy-cleaning.md#measurements) defines the implemented bounds.

## Supplier clarifications

| Date | Finding | ETL interpretation |
|---|---|---|
| 24 Sep 2026 | Sound stored as dB × 10 | Divide by 10 |
| 24 Sep 2026 | UV stored as UV index × 100 | Divide `uvb` by 100 |
| 24 Sep 2026 | Light already in lux | No rescaling |
| 29 Sep 2026 | PM range 0–500 µg/m³ | Filter each PM independently |
| 29 Sep 2026 | PC unavailable when associated PM is invalid; no specified effective PC range | Require all three PM values valid; apply technical PC bounds |
| 29 Sep 2026 | Raw body/skin labels reversed; zero denotes unavailable temperature | Use reversed labels as default; apply provisional correction below |

Requiring all three PM values is an ETL interpretation of the supplier's PC
association rule. Invalid measurements become `NULL` independently except where
an explicit paired rule applies. Raw data is never modified.

## Provisional correction of intermittent temperature-channel swaps

Some participant-days show an apparent reversal of the default mapping
(raw `skintemp` → body; raw `bodytemp` → skin).

1. Use unambiguous participant-minutes with both raw temperatures in 20–42 °C.
2. Compute paired means for each UTC participant-day/five-minute bucket.
3. Set `delta = abs(mapped_bodytemp - 36.5) - abs(mapped_skintemp - 36.5)`.
   Vote for an additional swap if `delta > 0.7`, against if `delta < -0.7`;
   otherwise abstain.
4. Reverse the default mapping for the entire day if at least 12 buckets vote
   and at least 80% of votes favour swapping; otherwise keep the default.
5. Apply the final validity bounds in [tidy cleaning](tidy-cleaning.md#smartwatchlow).

The classifier is study-derived, not supplier-validated; within-day changes and
residual misclassifications are possible. Late uploads trigger reconstruction of
complete affected participant-days. On 2 December 2026, the body range was
narrowed following clinical feedback; the skin range remains broad to preserve
potential environmental exposure effects. Bounds are QC rules, not diagnostic
or manufacturer-validated thresholds.

The empirical body/skin relationship suggests that body temperature is a derived
estimate. D7.7 describes only a skin-contact thermistor and signal processing;
the exact conversion and clinical validation remain unknown. Do not treat the
two channels as independent physiological measurements without confirmation.

## Calibration still unresolved

The supplier identified MyAir internal heating and orientation-dependent light/UV
response. Calibration formulas from another project have not been implemented.
Sound and UV rescaling is not physical calibration. The sound ceiling and UV
sentinel bounds are operational rules, not validated hardware limits.

Other open issues: sound weighting/window; UV conversion/calibration; PC constant
sequences; step/cal export semantics; firmware-dependent sleep-state codes;
sleep date/nap meaning; GPS sampling schedule. The reviewed SQL does not contain
a PC plateau-removal rule. See [devices](devices.md) for hardware limitations.

## UV precision: readings versus aggregate means

Raw `uvb` is integer (schema checked 14 October 2026); after rescaling, individual
readings have 0.01-index increments. Tidy stores `DOUBLE`. Aggregates round to
2 decimals: e.g. one reading of 0.01 and four zeros average to 0.002, stored as
0.00. This is rounding, not missingness. See [aggregation precision](aggregations.md#numerical-precision).
