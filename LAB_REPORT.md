# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/bloodysh/ai53-leaf-phase2
- Expected model version: `phase1-reference-v1`
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: `770f4d3c4d50ff2d0604ab05dcc77f547fa5eb61`

### Question 1 · Explanation

Answer: The model version (`phase1-reference-v1`) identifies the trained artifact itself: which weights, training run and label set are inside `model/bean-cnn.onnx`. It is stored in the ONNX metadata, so the running API can report exactly which model produced a prediction. The Git SHA identifies one exact snapshot of the whole project at a point in time: the code, configuration, Dockerfile, data samples and the model file as committed. The two are complementary. The model version says *which model*, while the SHA says *which complete release* (code + model + environment) is being built, tested and deployed, so any result can be traced back to the exact files that produced it.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: 7 passed
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):

```json
{"label":"angular_leaf_spot","confidence":0.5016347169876099,"model_version":"phase1-reference-v1"}
```

### Question 2 · Explanation

Answer: `/health` only shows that the web process is running and answering HTTP requests; it returns `ok` even if the model failed to load. `/ready` checks that the model artifact was actually loaded at startup (`app.state.model` is not `None`) and returns its `model_version`, otherwise it answers 503. That makes `/ready` the right check before sending traffic (Render uses it as the health check path). The model version is part of every prediction response so each result can be traced to the exact model that produced it. This lets us detect a wrong or stale model after a deployment, compare results across versions, and audit or debug individual predictions later.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: `main`
- Local commit SHA: `87cb5b62697ad671407f0d7408d182c36d83ff5a`
- Local API test count: 7 passed
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): `main`
- Actions run URL: https://github.com/bloodysh/ai53-leaf-phase2/actions/runs/46646604838
- `tests` job status: `PASS`
- `docker-build` job status: `PASS`
- Container smoke result or first failed CI step:

```text
PASS GET /ready (model_version=phase1-reference-v1)
PASS GET /health
PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)
```

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer: `needs: tests` makes the `docker-build` job depend on the `tests` job: it only starts after `tests` finishes successfully, and it is skipped if the tests fail. So we never spend time building, starting and smoke-testing an image of code that is already known to be broken. The pull request run tests a temporary trial merge of `ci-checks` into the `main` of that moment, not the commit that really ends up on `main`. After merging, the merge commit is a new SHA, and `main` may also have received other changes in the meantime. Checking the push run on `main` confirms that this exact SHA, the one we will stage and deploy, passed both the tests and the Docker build and smoke check.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): `LOCAL`
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: `87cb5b62697ad671407f0d7408d182c36d83ff5a`
- Expected model version from Checkpoint 1: `phase1-reference-v1`
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): `phase1-reference-v1`
- Smoke check result (`PASS` or `FAIL`): `PASS`
- First error, if any: none
- Earlier Render attempt, if switching to local (URL if available and reason for switching): none, local staging was chosen directly

### Question 4 · Explanation

Answer: No, I would not approve it. A 200 from `/health` only proves that the process is up; it says nothing about which model is serving. An unexpected `model_version` means users would get predictions from a model that was not the one tested and approved, so the release does not match what we validated. First I would check what was actually deployed: compare the deployed commit SHA with the one recorded in Checkpoint 3, then check which model artifact is inside that build (the `model/bean-cnn.onnx` file and its metadata in that commit, and whether the Docker image was built from the right commit or from a stale cache or older image). I would also look at `/ready` and the startup logs to confirm which version was loaded. Then I would redeploy the correct SHA, or roll back, and rerun the smoke check before approving.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574 | 0.47574189751633994 | K-S p_value | 0.8079631540901643 | 0.05 | NO DRIFT |
| `SHIFTED` | 0.4724440528104574 | 0.16466240836601304 | K-S p_value | 1.6911233892144742e-17 | 0.05 | DRIFT |

- Final full test count: 9 passed

### Question 5 · Explanation

Answer: Evidently compares the brightness of each batch with the reference using a Kolmogorov–Smirnov test and flags drift when the p-value is at or below the 0.05 threshold. For CURRENT the p-value is 0.808, far above 0.05: the two brightness distributions are statistically compatible (means 0.476 vs 0.472), so the result is NO DRIFT. For SHIFTED the p-value is about 1.7e-17, far below 0.05: it is practically impossible for this batch to come from the reference distribution (mean brightness fell from 0.472 to 0.165), so the result is DRIFT. In real life such a shift could come from photos taken in poor light (early morning, evening, shade or indoors), a new phone or camera with different exposure settings, a change in the image pipeline (compression, auto-exposure), or a dirty lens. Drift only tells us that the *inputs* changed, not whether the predictions are still right. The model still returns a label and a confidence for dark images, and confidence is not the same as being correct. To measure accuracy we need the true labels for recent images (for example from an expert checking a sample) and compare them with the predictions.

### Milestone 5.5 · Team decision (draft for team discussion)

- CURRENT (p = 0.808, NO DRIFT): **MONITOR**. Incoming photos match the reference brightness, so there is no reason to act. Next step: keep running the same comparison on each new batch.
- SHIFTED (p ≈ 1.7e-17, DRIFT, mean brightness 0.472 → 0.165): **REPAIR**. The cause is known and on the input side (darkened photos, i.e. poor lighting), so first fix the cause: improve capture conditions or guidance for users, or add a brightness check that rejects or warns on too-dark photos. Then label a sample of recent images to measure accuracy. Retrain (for example with brightness augmentation) only if dark photos are expected to stay and accuracy on labeled dark images is too low.
- Extra case (lower accuracy on recent labeled images after a repair, another model version available): first evaluate the other version offline on the same recent labeled images and on the original test set. If it is clearly better on recent data and not worse on the original data, switch versions; retraining is slower and is the right choice if no existing version handles the new data well. In staging, check that `/ready` and `/predict` report the new expected `model_version`, that the deployed SHA matches the CI-tested commit, that the smoke check passes, and compare its predictions on a labeled sample before approving.
