# Question 3 — Hormone Insight Engine

## Design goal

Generate personalized, natural-language cycle insights (fertile-window approach, ovulation confirmation, variability alerts, insufficient-data notices) by combining a longitudinal per-user hormone model with an LLM that is restricted to *phrasing* already-computed facts, never *deciding* them.

## Architecture

```
Test devices/app logs → Ingestion → Time-series store (per-user hormone + cycle events)
                                          │
                                          ▼
                              Feature engineering (cycle day, days-since-LH-rise, rolling stats)
                                          │
                          ┌───────────────┴───────────────┐
                          ▼                                ▼
              General model (batch, cross-user,     Per-user fine-tune (incremental,
              retrained periodically)                 triggered on each new measurement)
                          └───────────────┬───────────────┘
                                          ▼
                       Prediction layer: ovulation date + CI, hormone-today estimate,
                       period start/end dates, prediction-error tracking, variability stats
                                          ▼
                  Deterministic insight-selection logic (which of the 4 message types applies,
                  gated by the ≥3-measurements/error-threshold rule; PdG confirmation check)
                                          ▼
                    LLM phrasing layer (templated prompt injection of the above facts only,
                    with output validated against a fallback static template)
                                          ▼
                                     App / notification
```

The key architectural principle: everything above the LLM phrasing layer is deterministic and auditable (model predictions, thresholds, rule checks). The LLM never originates a fact — it only phrases facts that have already been computed and gated, which keeps hallucination risk and medical-claim risk contained to a single, testable layer.

## Ovulation / fertility prediction

- Train a general prediction model on cross-user data, with performance evaluated on held-out users.
- Fine-tune per user: update the trained weights using only that individual's data (exclude the original general-population data from this update step).
- The user's first measurement already yields an initial ovulation-date prediction, seeded from the general model.
- Require at least 3 measurements from the user **and** a prediction error below a defined threshold before surfacing ovulation-date predictions. If either criterion isn't met, surface "We need more tests this cycle to generate a reliable insight" instead.
- Once the personalized pattern is established with sufficiently low error, communicate the highest-probability ovulation date (with a confidence interval, consistent with the Q2 approach).
- LLM prompt is grounded in: the user's most recent measurement, the model's predicted hormone level for today (used when a measurement isn't available), the highest-probability dates for key milestones (next ovulation, next period start/end), and rate-of-change metrics over recent measurements to substantiate where the user currently sits in her cycle.

## PdG-based ovulation confirmation (distinct from prediction)

The "PdG pattern may be consistent with ovulation confirmation" insight is a different signal from forward-looking ovulation prediction: it's a **retrospective, rule-based** check rather than a model output. A sustained PdG rise above a defined threshold for N consecutive days is a standard biochemical marker that ovulation has already occurred, independent of what the forward-looking model predicted. This is deliberately kept simple and rule-based (not model-dependent) so it can:
- Be surfaced as its own confirmation message once the threshold is crossed.
- Double as a labeling signal for training data — confirmed ovulation dates from PdG rises are used as ground truth to evaluate/retrain the prediction model in the first place.

## Cycle variability metrics

- Continuously track prediction error for key hormone levels and for ovulation/period start-stop dates once prediction reporting has begun. A consistent increase in error triggers a "departing from baseline" message.
- Compute descriptive statistics of cycle-length variability (e.g. variance) and compare against:
  - The population average across the full user base, to flag unusually high variability relative to other users.
  - The user's own variability history via a rolling window, to flag a change relative to her personal baseline.

## LLM integration and guardrails

- The core value of the LLM is contextualizing user data across several time lags rather than reporting a single current value — e.g. recognizing that PdG has been elevated for several consecutive days and framing that as ovulation confirmation. This kind of temporal pattern-reading is more powerful than showing just the latest measurement, and offloads interpretation work that would otherwise fall on the user trying to read a raw time-series chart herself.
- The LLM can further contextualize the hormone/cycle signal against other personalized information already held about the user — e.g. reading a logged mood dip as a partial function of the current hormonal phase rather than an isolated symptom, or conditioning the interpretation on age and menopause status, which materially change what a given hormone pattern means (e.g. perimenopausal hormone variability should not be read the same way as a reproductive-age irregular cycle). These attributes are injected into the prompt alongside the time-series facts, subject to the same guardrail: the LLM interprets and connects the given facts, it does not invent new ones.
- The LLM is also used because natural, varied, empathetic phrasing reads better than static templates repeated every cycle — but it is not trusted to introduce facts.
- Prompt structure is a fill-in-the-template task: the LLM is instructed to phrase only the injected facts (latest measurement, today's predicted level, milestone dates, rate-of-change, variability flags) and explicitly not to add new numbers, dates, or diagnostic/medical claims.
- Output is validated post-generation (e.g. checking that no dates/numbers appear in the response other than those injected) before being shown to the user.
- If the LLM call fails or its output fails validation, fall back to a static, pre-approved template using the same injected facts, so the user still receives a safe, correct message.

## Monitoring and retraining cadence

- Per-user models update incrementally on every new measurement (online update).
- The general cross-user model is retrained on a schedule (e.g. monthly) as more users and cycles accumulate.
- Prediction error is monitored both at the population level (drift detection — is error trending up across users, indicating the general model needs retraining) and at the per-user level (already covered by the variability-tracking logic above, which reuses the same error signal to detect a user's cycle departing from her own baseline).

## Safety and regulatory framing

Since this system produces fertility- and health-related claims, message wording is kept probabilistic and non-diagnostic by design ("your pattern **may** suggest..." rather than "you **are** ovulating"). Because the LLM layer is restricted to phrasing pre-approved, fact-gated templates rather than open-ended generation.
