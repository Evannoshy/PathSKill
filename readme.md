# PathSKill (Singapore Career Companion & Company Intelligence)

A prototype combining a **TypeScript / React** Singapore career companion interface (`app/app.ts`, `website.ts`) with **Python scikit-learn & Transformers** company segmentation experiments (`nus_model.py`, `extract.py`).

## Contents

- `app/app.ts` & `website.ts`: Singapore-context career tracks (Finance, Tech), SkillsFuture/GovTech/MAS industry feed, and resume workflow prototype.
- `nus_model.py`: Company segmentation & anomaly detection pipeline using `StandardScaler`, `KMeans` clustering, `IsolationForest`, and Hugging Face `transformers` pipeline on `cleaned_data.csv`.
- `extract.py` & `extract_needed_columns.py`: Dataset preprocessing utilities.