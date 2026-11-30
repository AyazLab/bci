# LLM-Augmented BCI Dataset

This dataset contains session-level behavioral performance results and calibration model reports for the 23 participants included in the publication "On-Device LLM-Augmented P300 BCI for Conversational Communication in ALS". The directory structure groups material by participant and session.

```text
participants.tsv
sub-<participant>/
  sessions.tsv
  ses-S001/
    model_report.txt
  ses-S002/
    validation.tsv
  ses-S003/
    beh/
      performance.tsv
  ses-S004/
    beh/
      performance.tsv
  ses-S005/
    beh/
      performance.tsv
  ses-S006/
    beh/
      performance.tsv
```

- `participants.tsv` links each participant folder to its study code and cohort.
- `sessions.tsv` lists the session identifier, system, system order, and task for one participant.
- `ses-S001/model_report.txt` contains the calibration model results. When multiple calibrations were recorded, the file includes a section for each.
- `ses-S002/validation.tsv` contains one row per validation attempt. It records the target, output, completion status, performance, selection accuracy, and duration. When a final summary is unavailable, selection counts and accuracy describe the recorded selections and unavailable metrics use `n/a`.
- `beh/performance.tsv` contains one row of behavioral performance results for that session.

Session 1 is calibration and session 2 is validation. Sessions 3 and 4 contain the copy and conversation tasks for the first system. Sessions 5 and 6 contain those tasks for the second system. Regular and LLM system order is counterbalanced across participants. Consult `sessions.tsv` for each participant's assignment.
