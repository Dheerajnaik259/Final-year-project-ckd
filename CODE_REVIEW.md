# CKD 30-Day Readmission Predictor — Technical Review

**Reviewed:** 28 August 2026
**Scope:** full repository — architecture, ML methodology, clinical logic, security, tests, hygiene
**Lens:** final-year academic project, judged against what an examiner or viva panel will probe

---

## 1. Verdict

This is an ambitious, genuinely full-stack project. The breadth is real: a React 18 + Vite frontend, a Flask API, Supabase auth and persistence, a scikit-learn ensemble, LLM-generated recommendations, and a clinical layer that correctly implements KDIGO staging and the Tangri Kidney Failure Risk Equation. The engineering hygiene is better than typical for student work — secrets are properly gitignored, the backend re-validates every payload server-side rather than trusting the client, and there is a real pytest suite. Someone has clearly put in the hours, and parts of the clinical transcription are more careful than a lot of published code.

But the project has one defect that undermines its central claim, and a second that undermines its central artefact. Both are the kind of thing an examiner finds in ten minutes.

**First: every performance number in the README is inflated by data leakage.** `Train.py` applies SMOTE to the entire dataset *before* splitting into train and test. Roughly 41% of the reported test set consists of synthetic points interpolated from rows that are simultaneously in the training set. The scaler is also fitted on all data, and cross-validation runs on the already-resampled matrix. The headline "91.75% accuracy, ROC-AUC 0.9727" does not describe generalisation performance. It cannot be defended in a viva.

**Second: the machine learning model barely influences the output, and in the deployed app it never runs at all.** At inference the model probability is passed through `max(model_probability, clinical_probability_floor(severity_score))`, where the floor comes from a four-row lookup table. Any patient scoring ≥12 on a hand-written severity scale is forced to "High" regardless of what the ensemble predicts. Worse, the deployed frontend never reaches the backend — a configuration mismatch means it silently falls back to a client-side step function that returns one of five hardcoded probabilities, and then labels that number `model_probability` in the response it hands to the UI.

Neither problem is fatal to the project. Both are fixable, and the fixes are mostly deletions and reorderings rather than new work. The dangerous outcome is presenting this as-is and being asked "walk me through your train/test split" — so the honest reframing described in Section 4 matters more than any individual code change.

**Grade posture.** As submitted, the ML contribution is not defensible and the demo has a latent crash. With the Section 4 remediations — which are perhaps two days of work — this becomes a solid, honest project whose clinical layer is a genuine strength.

---

## 2. Findings by severity

| # | Severity | Finding | Location |
|---|---|---|---|
| F1 | **Critical** | SMOTE applied before train/test split — all reported metrics invalid | `backend/model/Train.py:532-548` |
| F2 | **Critical** | Deployed frontend never calls the backend; rule engine output mislabelled as `model_probability` | `frontend/src/services/api.js:70-76`, `clinicalEngine.js:269-271` |
| F3 | **Critical** | Rule-based floor overrides the model; model can only ever raise risk | `backend/model/predict.py:40` |
| F4 | **High** | `predGenderVal` is never declared — ReferenceError blanks the app for any user without a profile sex | `frontend/src/pages/Landing.jsx:547` |
| F5 | **High** | Scaler fitted on the full dataset before splitting | `backend/model/Train.py:133-136` |
| F6 | **High** | Cross-validation run on leaked, resampled data | `backend/model/Train.py:226-228` |
| F7 | **High** | RLS policies grant `anon` unrestricted read/write over a table holding patient data | `docs/supabase_schema.sql` |
| F8 | **High** | `require_auth` fails open when `SUPABASE_JWT_SECRET` is unset; client-supplied `user_id` then trusted | `backend/auth/jwt_guard.py`, `routes/predict.py:66-69` |
| F9 | **Medium** | Family history scored as if it were an active diagnosis | `backend/model/clinical.py:113-125` |
| F10 | **Medium** | "SHAP" shown in the UI is not SHAP; real SHAP output is written to disk and never read | `clinical.py:276-310`, `Train.py:468` |
| F11 | **Medium** | Risk-driver chart silently renders fabricated patient values when the real list is empty | `frontend/src/components/RiskCharts.jsx:139-147` |
| F12 | **Medium** | Backend and frontend clinical engines disagree — KDIGO cell, KFRE baselines, marker weights | multiple |
| F13 | **Medium** | KDIGO G4/A1 is "High" in the backend; the guideline says very high risk | `backend/config/clinical_constants.py:93` |
| F14 | **Medium** | `ckd_stage` derived from eGFR at inference but only 69.5% consistent in training data — train/serve skew | `backend/schemas/patient.py:93-96` |
| F15 | **Low** | Pickled models committed to git and loaded with `pickle.load`; debug mode on; exception text returned to clients | `model/loader.py:37-39`, `routes/predict.py:79` |
| F16 | **Low** | README duplicated verbatim at two paths and out of sync with the code; dead artefacts committed | repo root |

---

## 3. Detailed findings

### F1 — SMOTE before the split invalidates every reported metric *(Critical)*

This is the finding that matters most, so it is worth being precise about the mechanism rather than just naming it.

In `Train.py`, the pipeline order is:

```python
# lines 532-548
X, y, scaler, feature_names = preprocess(df, target_col="readmitted")

sm = SMOTE(random_state=42)
X_res, y_res = sm.fit_resample(X, y)          # SMOTE over the ENTIRE dataset

X_train, X_test, y_train, y_test = train_test_split(
    X_res, y_res, test_size=0.2, stratify=y_res, random_state=42
)                                              # split happens AFTER
```

SMOTE creates a synthetic minority sample by picking a real minority point, picking one of its *k* nearest minority neighbours, and interpolating between them. Because resampling happens before the split, a synthetic point can land in the test set while both of its parent points sit in the training set. The model has effectively already seen a linear combination of the answer.

The arithmetic in your own README confirms this. The dataset is 1697 negative and 303 positive. SMOTE balances the minority up to 1697, giving 3394 rows; 20% of that is 679. Your reported confusion matrix is 308 + 315 + 32 + 24 = **679**. So the test set is unambiguously drawn from the resampled pool, and of the 3394 rows, 1394 are synthetic — **41% of the evaluation set is interpolated data**.

I measured the size of the distortion empirically. Because the environment could not install scikit-learn, I wrote a pure-NumPy SMOTE and k-nearest-neighbour classifier and ran both pipeline orderings on your actual `ckd_clinical_data.csv`. A k-NN stand-in is not your ensemble, so treat the absolute numbers as indicative and the *gap* as the finding:

| Pipeline | Test n | Accuracy | ROC-AUC |
|---|---|---|---|
| Majority-class baseline (predict "no readmission" always) | — | 84.85% | 0.500 |
| Your ordering (SMOTE → split) | 678 | 85.84% | 0.9317 |
| Correct ordering (split → SMOTE on train only) | 400 | 73.75% | 0.7390 |
| **Leakage inflation** | | **+12.1 points** | **+0.193** |

Two things follow, and both are uncomfortable.

The leak is worth roughly +0.19 AUC — the right order of magnitude to explain the distance between a plausible 0.74–0.78 and your claimed 0.9727.

More importantly, **your 91.75% accuracy is barely above the do-nothing baseline of 84.85%**. On a dataset that is 15.2% positive, a model that always predicts "not readmitted" scores 84.85%. Accuracy is close to meaningless here and you should stop reporting it as the headline. This is a point an examiner will press, and "my model beats always-guessing-no by 7 points" is a much weaker claim than "91.75% accurate" sounds.

There is also a ceiling argument that is independent of any experiment. The strongest single-feature correlation with `readmitted` in your data is **0.367**. Thirteen features that individually correlate at ≤0.37, with no strong interactions visible, cannot honestly produce 0.9727 AUC. The number is arithmetically implausible on its face, which is exactly why it invites scrutiny.

**Fix.** Split first, then resample only the training fold:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
X_train, y_train = SMOTE(random_state=42).fit_resample(X_train, y_train)
```

Better still, wrap scaling and SMOTE in an `imblearn.pipeline.Pipeline` and hand *that* to `cross_val_score`, which makes leakage structurally impossible rather than a thing you have to remember. Then report ROC-AUC, PR-AUC, precision, recall and the confusion matrix on the untouched test set, always alongside the 84.85% baseline.

### F2 — The deployed app never calls your model, and misreports what produced the number *(Critical)*

This is the one that would sting most in a live demo, because the app appears to work.

`frontend/src/services/api.js` decides whether to contact the backend:

```javascript
// lines 50-68
function isLocalDev() {
  return typeof window !== "undefined" &&
    (window.location.hostname === "localhost" || ... );
}
function hasRemoteBackend() {
  return import.meta.env.VITE_API_URL &&
    !import.meta.env.VITE_API_URL.includes("localhost") &&
    !import.meta.env.VITE_API_URL.includes("127.0.0.1");
}

// lines 70-76
export async function predictReadmissionRisk(patientData, userId = null) {
  // On Vercel without a cloud backend URL: use client-side fallback immediately
  if (!isLocalDev() && !hasRemoteBackend()) {
    const fallback = calculateLocalPrediction(patientData);
    fallback.source = "offline_estimate";
    return fallback;
  }
```

Your `frontend/.env` sets `VITE_API_URL=http://localhost:5000`. On any deployment that isn't served from localhost, `isLocalDev()` is false and `hasRemoteBackend()` is also false — because the configured URL *contains* "localhost". Both guards fail, and the function returns the client-side fallback **without even attempting a network request**. Flask, the ensemble, SHAP, the floors, Supabase persistence: none of it is reached.

What runs instead is `calculateLocalPrediction` in `clinicalEngine.js`:

```javascript
// lines 221-237
const severityScore = calculateSeverityScore(patientData);
let probability;
if (severityScore >= 12) probability = 75.0;
else if (severityScore >= 8) probability = 60.0;
else if (severityScore >= 4) probability = 45.0;
else if (severityScore >= 2) probability = 30.0;
else probability = 15.0;

if (prior > 0) probability += Math.min(8, prior * 2.5);
if (gfr > 0 && gfr < 30) probability += 5;
```

A five-branch step function with two small additive nudges. The output can take only a couple of dozen distinct values across the entire input space.

The part that turns a configuration bug into an integrity problem is what it reports:

```javascript
// lines 269-271
model_probability: probability,
clinical_floor: probability,
final_probability: probability,
```

All three fields are set to the same rule-derived number, and the UI renders `model_probability` as though a model produced it. If an examiner opens the deployed app, enters a patient, and sees "Model probability: 75%", that figure came from an `if` statement. Nothing in the interface discloses this. `source` is set to `"offline_estimate"` — so the information exists in the payload — but it is not surfaced where the number is displayed.

**Fix.** Two parts, and do both. Technically: deploy the Flask backend, set `VITE_API_URL` to its real URL, and let the offline path trigger only on genuine network failure. Honestly: when the offline engine answers, the UI must say so — label the number "rule-based estimate (backend unavailable)" and stop populating `model_probability` with a value no model produced. Reporting a heuristic under a field named `model_probability` is the kind of thing that reads as misrepresentation even when it began as convenience.

### F3 — The floor overrides the model *(Critical)*

Even when the backend *is* reached, the ensemble's influence is limited by design:

```python
# backend/model/predict.py:40
model_probability = model.predict_proba(input_scaled)[0][1]
severity_score = clinical_severity_score(patient_data)
probability = max(model_probability, clinical_probability_floor(severity_score))
```

The floors come from `shared/clinical_config.json`, and the risk tiers are High ≥0.70, Medium ≥0.40:

| Severity score | Floor | Forced tier |
|---|---|---|
| ≥12 | 0.75 | **High** |
| ≥8 | 0.60 | Medium |
| ≥4 | 0.45 | Medium |
| ≥2 | 0.30 | Low |

The severity scale maxes out at 26 points, and these thresholds are easy to reach. A patient with eGFR 50 (+1), creatinine 1.6 (+1), diabetes (+1) and hypertension (+1) hits exactly 4 and is floored at 45% — **Medium, whatever the model says**. A plausible advanced-CKD patient — eGFR 25 (+3), creatinine 2.5 (+2), BUN 45 (+2), proteinuria 1.5 (+2), potassium 5.6 (+2), diabetes (+1) — reaches 12 and is forced to **High**.

Because it is `max()`, the model can only ever push risk *up*. It can never move a patient the rules called high-risk into a lower tier. Across most of the realistic input space the rules decide the answer and the ensemble is decoration.

Your own test suite codifies this as intended behaviour (`test_clinical.py:63-66` asserts `clinical_probability_floor(score) == 0.75` for the advanced-CKD patient), so this is a deliberate design decision, not an accident. That is defensible — a safety net that prevents a model from under-triaging a visibly sick patient is a real pattern in clinical software. What is not defensible is calling the system a machine-learning predictor without disclosing that a rule table dominates it.

**Fix.** Pick one of three positions and state it plainly in the report. Either (a) remove the floor and let the model be the model, using the floor only to raise a separate clinical alert flag; or (b) keep the floor and reframe the project honestly as a rules-first clinical decision-support tool with ML assistance — then *quantify* how often the floor binds, which is a genuinely interesting result worth a figure; or (c) keep both but surface both numbers in the UI so the user sees model output and clinical floor side by side. Option (b) is the most intellectually honest given what you have built, and "the floor overrode the model in 64% of cases" is a better viva answer than any accuracy figure.

### F4 — Undeclared variable blanks the app for users without a profile sex *(High)*

`frontend/src/pages/Landing.jsx`:

```javascript
// lines 544-548
const displayAge = profile?.age ? `${profile.age}` : predAge ? `${predAge}` : "Not specified";
const displayGender =
  formatSexOrGender(profile?.sex) ||
  formatSexOrGender(predGenderVal) ||     // predGenderVal is never declared
  "Not specified";
```

`predGenderVal` appears exactly once in the entire `src` tree and is declared nowhere. Line 534 defines `predAge` from `latestVitals`; the parallel `predGenderVal` declaration was clearly intended and simply never written.

The failure is conditional, which is why it has survived. `formatSexOrGender` returns `null` for an absent value, so if `profile.sex` is set, `||` short-circuits and the undeclared identifier is never evaluated. But when `profile.sex` is missing, null or empty, the second operand *is* evaluated and throws `ReferenceError: predGenderVal is not defined` during render.

There is **no error boundary anywhere in `src`** — I grepped for `ErrorBoundary`, `componentDidCatch` and `getDerivedStateFromError` and found nothing. So React unmounts the whole tree and the user gets a blank white page. `Landing` serves both `/` and `/dashboard`, and `path="*"` redirects to `/dashboard`, so the crash covers effectively every entry point.

This is precisely the bug that works on your machine — your profile has a sex set — and fires the moment an examiner creates a fresh account. Fix the declaration, and add an error boundary around `<Routes>` so that no single component fault can blank the entire application.

### F5, F6 — Two further leaks in the same pipeline *(High)*

The scaler is fitted before any split (`Train.py:133-136`):

```python
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)   # test-set means and variances leak into training
```

And cross-validation runs on the already-resampled training matrix (`Train.py:226-228`), so the reported "5-Fold CV mean 90.64%" inherits the same contamination and provides no independent check. This is why the CV score agreeing with the test score gave false reassurance — both were measuring the same leak. Fitting the scaler inside a pipeline that is passed to `cross_val_score` fixes both at once.

### F7, F8 — Anonymous access to patient data, and auth that fails open *(High)*

`docs/supabase_schema.sql` defines correct `authenticated` policies and then adds:

```sql
CREATE POLICY "Allow anonymous inserts" ON predictions FOR INSERT TO anon WITH CHECK (true);
CREATE POLICY "Allow anonymous reads"   ON predictions FOR SELECT TO anon USING (true);
```

The `predictions` table stores `patient_data JSONB` and `full_result JSONB` — age, sex, creatinine, eGFR, comorbidities. The Supabase anon key ships inside the browser bundle by design, so it is public. These two policies therefore let **anyone on the internet read and write every patient record in the table**. The DELETE policy (`USING (auth.uid() = user_id OR user_id IS NULL)`) similarly lets anonymous callers delete any row with a null `user_id`.

Compounding this, `auth/jwt_guard.py` fails open:

```python
secret = _jwt_secret()
if not secret:
    # Auth disabled — allow unauthenticated access for local dev
    g.user_id = None
    return view(*args, **kwargs)
```

`SUPABASE_JWT_SECRET` is not present in your `.env`, so `require_auth` currently authenticates nobody. And `routes/predict.py:66-69` then falls back to a client-supplied identifier:

```python
if _jwt_secret():
    user_id = g.user_id
else:
    user_id = request_data.get("user_id")
```

With no secret configured, any caller can write records attributed to any user they name.

To be fair on the parts that are right: I verified with `git ls-files` that no `.env` file is committed, and I confirmed by decoding only the non-secret payload segment of the Supabase JWT that the backend uses the **anon** key rather than `service_role`. Those are both correct choices and worth saying so. The problem is the policies and the fail-open guard, not leaked credentials.

**Fix.** Drop both `anon` policies. Set `SUPABASE_JWT_SECRET` and make the guard fail *closed* — return 401 when no secret is configured, with an explicit, loudly-logged `AUTH_DISABLED=true` opt-out for local development only. Never derive identity from the request body.

### F9 — Family history counted as active disease *(Medium)*

`backend/model/clinical.py:113-125`:

```python
has_diabetes = any(
    parse_numeric(patient_data.get(field)) > 0
    for field in ("Diabetes", "diabetes", "FamilyHistoryDiabetes", "AntidiabeticMedications")
)
has_hypertension = any(
    parse_numeric(patient_data.get(field)) > 0
    for field in ("Hypertension", "hypertension", "FamilyHistoryHypertension")
)
```

A patient whose father had diabetes but who is not diabetic scores the diabetes point. Family history is a risk factor for *developing* a condition, not evidence of having it, and it should not contribute to an acute severity score. Because a patient needs only 4 points to be floored into Medium, two spurious family-history points are a third of the way there. Separate the fields.

### F10 — The explainability is not SHAP *(Medium)*

`Train.py` does compute real SHAP values with `shap.TreeExplainer` (line 258) and writes `shap_importance.csv` (line 468). I grepped the whole backend and frontend: **nothing reads that file**, and SHAP is imported nowhere outside `Train.py`. It is a training-time artefact only.

What the UI actually displays comes from `extract_top_clinical_risk_factors` (`clinical.py:276-310`), a hand-rolled deviation heuristic:

```python
impact_score = min(weight * (1 + abs(deviation)), 1.0)
```

That is a fixed weight scaled by how far a value sits outside its reference range. It is not a Shapley value, it is not model-derived, and it would return the identical output if you deleted the model entirely — it never touches it.

In fairness, the *user-facing* labels are honest: the component renders "Top Clinical Risk Drivers" with the tag "Clinical Weight" (`RiskCharts.jsx:171-172`). Nothing on screen claims SHAP. The misrepresentation is internal and documentary — the component is named `SHAPBarChart` (line 138), the CSS classes are `.shap-*`, and the README lists SHAP explainability as an application feature when it is only a training-script by-product. Rename the component, and either wire the real per-prediction SHAP values into the API response — which is very achievable, you already have a `TreeExplainer` — or describe this in your report as rule-based feature attribution, which is what it is.

### F11 — The chart invents patient values when data is missing *(Medium)*

`RiskCharts.jsx:139-147`:

```javascript
const sampleFactors = [
  { feature: "SerumCreatinine", value: "2.1 mg/dL", impact: 0.35 },
  { feature: "PriorAdmissions",  value: "2 count",   impact: 0.28 },
  { feature: "GFR",              value: "45 mL/min", impact: 0.22 },
  ...
];
const dataList = factors && factors.length > 0 ? factors : sampleFactors;
```

If the real factor list is empty, the chart renders these five fabricated values with no visual indication that they are placeholders. A clinician-facing screen showing an invented creatinine of 2.1 mg/dL for a patient who has no creatinine on file is a serious interface defect, and the same pattern appears elsewhere — `routes/predict.py:54-63` omits `patient_data` and `has_blank_defaults` from the response, so `Landing.jsx` fills missing vitals from `|| 60`, `|| 130`, `|| 85` literals and displays them as if measured. Render an explicit empty state instead, and pass the real fields through the API.

### F12, F13 — The two clinical engines disagree with each other *(Medium)*

Maintaining the same clinical logic twice, in Python and JavaScript, has produced exactly the drift you would expect. The same patient can get different answers depending on which engine responded:

| Item | Backend | Frontend | Correct |
|---|---|---|---|
| KDIGO G4/A1 | `"High"` (`clinical_constants.py:93`) | `"Very high"` (`clinicalEngine.js:44`) | **Frontend** — the G4 row is red throughout the KDIGO 2012 heat map |
| KDIGO A2 label | `"Moderately increased"` | `"Moderate"` | either, but they must match — components string-compare these |
| KFRE 2-year baseline survival | `0.9832` | `0.975` (`clinicalEngine.js:72`) | **Backend** |
| KFRE 5-year baseline survival | `0.9365` | `0.924` (`clinicalEngine.js:73`) | **Backend** |
| eGFR reference range (attribution) | `[60, 150]` | `[90, 120]` (`clinicalEngine.js:155`) | inconsistent |
| Systolic BP weight | 0.08 | 0.15 | inconsistent |
| Haemoglobin weight | 0.10 | 0.15 | inconsistent |
| Marker set | has `ProteinInUrine`, `ACR` | has `PriorAdmissions` | inconsistent |
| Diabetes detection | includes family history and medications | `Diabetes` field only | see F9 |

Two of these deserve calling out specifically.

**The backend's KDIGO G4/A1 cell is wrong.** In the KDIGO 2012 CGA heat map the entire G4 and G5 rows are red — very high risk. Your backend downgrades G4/A1 to "High" while your frontend has it right. Since your test suite only checks G5/A3 (`test_clinical.py:69-70`), nothing caught it. Fill in the full matrix as a parametrised test.

**The frontend's KFRE baselines are mislabelled.** `clinicalEngine.js:79` says `"4-variable KFRE, non-North America baseline"`, but 0.975 and 0.924 are the *North American* cohort baselines from Tangri et al. 2011; the non-North-American values are 0.9832 and 0.9365, which is what your backend uses. So the frontend applies one cohort's calibration under the other cohort's label, and produces different kidney-failure risks than the backend for an identical patient. Please verify both pairs directly against the paper before your submission — this is a citation-level detail an examiner may well know.

**Fix.** Stop duplicating. `shared/clinical_config.json` already exists as the single source of truth for thresholds and coefficients — the backend reads it, the frontend does not. Import it into the frontend too, and add a parity test that runs a fixed panel of patients through both engines and asserts identical output. Also fix the doubled word at `clinicalEngine.js:190`: "structured outpatient outpatient care".

### F14 — Train/serve skew on `ckd_stage` *(Medium)*

`schemas/patient.py:93-96` derives `ckd_stage` from eGFR whenever the client omits it, via a 5-band mapping. But in your training CSV, eGFR and the supplied `ckd_stage` agree only **69.5%** of the time. So the model learned a relationship between eGFR and a `ckd_stage` that was partly independent of it, while at inference it receives a `ckd_stage` that is a deterministic function of eGFR — perfectly collinear with a feature already in the vector.

The two features also correlate at −0.83 through creatinine, so the model has three near-redundant views of kidney function among only thirteen features. Either drop `ckd_stage` and let the model use eGFR, or require it as genuine input and never derive it. Document which you chose and why; this is a good methodology point to raise proactively in a viva rather than have it raised at you.

### F15, F16 — Lower-severity items *(Low)*

Pickled models are committed to git and loaded with `pickle.load` (`model/loader.py:37-39`). `pickle` executes arbitrary code during deserialisation, so a model file is executable content — fine for your own artefacts, but worth a sentence in the report acknowledging it, and `joblib` with a checksum would be the better habit. Credit where due: `config/paths.py` explicitly documents "Models live in the repo (or CKD_MODEL_PATH), never ~/Downloads" and there is a test enforcing it, which is evidence of thoughtful prior hardening.

`FLASK_DEBUG=True` in `.env` enables the Werkzeug console — remote code execution if that ever reaches a public host. `routes/predict.py:79` returns `str(exc)` to the client, disclosing internal detail; log it and return a generic message with a correlation id. The two blocking Groq calls in the request path (`routes/predict.py:35,47`) put a third-party LLM's latency on your critical path, which will hurt during a live demo — cache or make them asynchronous.

On hygiene: the README exists twice, near-identically, at the repo root and at `ckd-readmission/README.md` (378 and 392 lines). Its project-structure tree omits the entire frontend `pages/` and `validation/` directories, the Supabase integration, `routes/history.py`, `services/supabase_service.py`, `model/clinical.py` and `model/loader.py` — so it describes an earlier version of the project. `__pycache__` and stray environment artefacts (`bin/node.exe`, `.venv`, `backend/venv`) are committed. `Train.py` has minor rot too: `df[col].fillna(..., inplace=True)` on line 83 triggers a pandas chained-assignment warning, and `use_label_encoder=False` on line 172 was removed in XGBoost 2.0+. Its docstring calls the CSV "actual clinical data" — if the data is synthetic or derived, say so explicitly, because an examiner asking about provenance and getting a vague answer is a bad moment.

---

## 4. What to do before submission

Ordered by return on effort.

**Do first — these are the difference between defensible and not.**

Reorder the pipeline in `Train.py` so the split precedes SMOTE and the scaler is fitted on the training fold only, ideally via an `imblearn` pipeline. Retrain, and record the honest numbers. Then rewrite every performance claim in the README and your dissertation to match, reporting ROC-AUC and PR-AUC alongside the 84.85% majority-class baseline, and demoting raw accuracy. Expect roughly 0.74–0.80 AUC. **A defended 0.76 scores better than an indefensible 0.97.** Write a short paragraph explaining that you found and corrected the leak — examiners reward demonstrated methodological understanding far more than a high number, and this converts your worst finding into evidence of rigour.

Declare `predGenderVal` and add an error boundary around `<Routes>`. Then deploy the backend and point `VITE_API_URL` at it, or, if you cannot, make the UI state clearly when it is showing a rule-based estimate. Drop the two `anon` RLS policies and make `require_auth` fail closed.

**Do next.**

Decide and document the model-versus-rules relationship (F3) — and quantify how often the floor binds, because that measurement is itself a result worth a figure. Separate family history from active diagnosis. Fix the backend KDIGO G4/A1 cell and reconcile the KFRE baselines against Tangri et al. Have the frontend import `shared/clinical_config.json` so the two engines cannot drift, and add a parity test. Replace the fabricated `sampleFactors` and the `|| 60` vitals defaults with honest empty states. Either wire real SHAP into the response or stop calling it SHAP.

**If time allows.**

Turn off debug mode, stop returning exception strings, de-duplicate the README and regenerate its structure tree, remove committed `venv`/`__pycache__`/binaries, and extend the tests to cover an end-to-end `predict()` call and the full KDIGO matrix.

---

## 5. Questions to expect in the viva

*"Walk me through your train/test split."* The one you must be able to answer cleanly. After the fix: split first, stratified, then SMOTE on the training fold only, scaler fitted inside the CV pipeline. If you are asked whether you had a leak, say yes, you found it, here is what it was worth — that answer is strong.

*"Your dataset is 15% positive and you report 91.75% accuracy. What does always predicting 'no' score?'"* 84.85%. Know this number before someone else says it to you.

*"Which feature drives your predictions?"* Careful — the honest answer is that a hand-weighted rule table drives them, not the model. Own that framing rather than being walked into it.

*"Show me where the model's output is used."* `predict.py:40`. Be ready to explain the `max()` and why a one-sided safety floor is a legitimate design choice in clinical software.

*"Is this SHAP?"* No — real SHAP is computed at training time and saved to CSV; the UI shows a weighted deviation heuristic. Have the rename done and the distinction clear.

*"Why does the frontend have its own clinical engine?"* Offline resilience. Then explain the drift it caused and the parity test you added.

---

## 6. What is genuinely good

It would be unfair to leave this at the defects, because several things here are done better than the norm.

The clinical transcription is largely careful and correct. `ckd_gfr_stage` implements the KDIGO G1–G5 bands exactly (`clinical.py:148-161`), `albuminuria_category` gets the A1/A2/A3 cut-points right, and the 4-variable KFRE in `kfre_4_variable` uses the correct functional form `1 − S₀^exp(LP)` with accurate Tangri coefficients and, on the backend, the correct baseline survivals. The `CLINICAL_FLAGS` thresholds — potassium ≥5.5, eGFR <30, BP crisis at 180/120, anaemia <10 g/dL, ACR >300 — are all clinically sensible. Getting KFRE right is not trivial and a lot of published implementations get the baseline term wrong.

The validation architecture is genuinely well done. `schemas/patient.py` uses Pydantic to accept both snake_case and PascalCase, back-fills aliases in both directions, and then **re-validates every field range server-side and enforces the required feature list**, raising a 400 rather than trusting the client's own Zod checks. Plenty of student projects validate only in the browser. This one does not, and that is the right instinct.

The backend test suite is real. Nine focused tests covering numeric parsing, severity scoring, KDIGO, KFRE applicability, payload aliasing, range rejection, missing-field rejection, the Groq fallback path, and a security regression test that model paths stay inside the repo. That last one, plus the explicit comment in `config/paths.py`, shows you found a security issue previously and fixed it deliberately.

Secrets are handled correctly: no `.env` is committed, and the browser-facing Supabase key is the anon key rather than `service_role`. CORS is restricted to an explicit whitelist rather than `*`. And the README's Limitations and Disclaimer section already states plainly that this is "an academic prototype, not a certified medical device" — that honesty is exactly right, and extending the same candour to the performance metrics and the model-versus-rules question is really all that Section 4 is asking of you.

The breadth is also worth crediting on its own terms. Auth, persistence with row-level security, a validated API, a trained ensemble, an LLM integration with a rule-based fallback, a clinical guideline layer, and a responsive UI is a lot of surface area to get working at all. The problems above are concentrated in methodology and configuration, not in an inability to build things.

---

*Prepared by reading every significant source file in the repository, verifying the class balance and feature correlations directly against `ckd_clinical_data.csv`, and reproducing the leakage effect with an independent NumPy implementation of SMOTE and k-NN. Line references were re-checked against the files at the time of writing. No project files were modified. No credential values are reproduced in this document.*
