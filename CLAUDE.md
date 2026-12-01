# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Siena's coursework repository for UCL BASC0005 Quantitative Methods 2 (QM_yum on GitHub, public). It holds her copies of the weekly workshop notebooks, saved from Google Colab. There is no build, lint or test setup: the work is Jupyter notebooks that run in Colab.

- Course site: https://oballinger.github.io/BASC0005/
- Lecturer's source repository: https://github.com/oballinger/BASC0005. The `oballinger/QM2` repository only redirects there.

## Working rules (from Siena)

1. The lecturer's original workshop notebooks and instructions are the primary reference. Prefer the methods and packages taught in the course over more advanced substitutes.
2. Preserve original teaching material. Never overwrite an original notebook without asking.
3. Keep assessed and non-assessed work clearly separated, and say which one a given piece of work is.
4. Explain Python in accessible language for a student learning data science.
5. Check calculations, data types, missing values, filtering and statistical assumptions before accepting a result.
6. Never invent numerical outputs or claim code ran when it did not. Say what was executed, by whom, and what remains unverified.
7. Before modifying files, explain the proposed change and let Siena review it.
8. Never commit or push to GitHub without Siena's explicit approval.

For assessed questions, prioritise reproducibility, technical accuracy, independent verification and genuine understanding.

## Layout

- `notebooks/WNN. <Topic>.ipynb`: Siena's copies of the workshop notebooks (Colab commits them as "Created using Colab"). Each ends with an **Assessed Question** section followed by a code cell where her answer goes.
- `qm_week1`: an older W01 notebook saved without the `.ipynb` extension.
- Siena's combined answers notebook ("problem sheet") lives in Google Drive and should be saved here before submission.

## Assessed questions

- The public workshop notebooks contain the assessed question structures, but each student's assessment parameters are individual.
- Siena's personalised questions are the Assessed Question sections in the notebooks in this repository (`notebooks/`). Treat them as the definitive source for all assessed calculations. (Checked 1 Dec 2026: they match the lecturer's notebooks W01–W06 word for word.)
- Never take parameters from anywhere else. Cross-reference every assessed answer against the question in this repository's notebook. If the Moodle quiz shows different values on the day, the quiz values win, so keep parameters as variables at the top of each answer cell.
- Each workshop notebook in `oballinger/BASC0005/notebooks/` contains an Assessed Question section.
- Answers are submitted through the Moodle "Problem Set Answers" quiz (window 00:00–23:59 GMT, Wednesday 16 December 2026).
- Assessment: Q1–Q11 (one mark each), three written items (two marks each), and repository link (one mark). Total: 18 marks.
- Marks reward correct analysis using individual parameters, identifying deliberately corrupted data, and explaining findings.
- The assessed datasets may contain planted problems, including swapped columns, text-formatted numbers, swapped latitude/longitude, impossible values, inconsistent labels or incorrect counts.
- Check data types, ranges, label variants, duplicates and suspicious values before accepting results. Compare against clean workshop data or original sources where available.
- Never assume every unusual value is an error. Investigate and explain anomalies before correcting anything.

## Non-assessed workshop exercises

- Help Siena work through incomplete non-assessed workshop exercises to build the knowledge needed for the assessment.
- Create separate working copies rather than modifying original teaching notebooks.
- Explain the purpose of each exercise, relevant Python syntax and statistical concepts.
- Allow Siena to attempt exercises before revealing solutions where useful.
- Check answers and explain errors.
- Prioritise exercises that directly support assessed questions. Do not spend unnecessary time completing every optional exercise.

## Notebook quality control

- When checking notebooks, distinguish between saved outputs and freshly executed results.
- Check whether notebooks run from a fresh kernel, from top to bottom.
- Identify dependencies on previously executed cells and variables.
- Do not treat an existing output as proof that the current code works.
- Preserve original notebooks and outputs unless Siena approves changes.

## Progress tracking

Maintain a record of:
- Non-assessed exercises completed.
- Assessed questions attempted and verified.
- Personal parameters used.
- Outstanding errors and corrections.
- Concepts Siena needs to revisit.
- Written answers completed.
- GitHub submission readiness.

Clearly distinguish between attempted, executed, independently checked and fully completed work.

## Running the notebooks

- Notebooks are written for Google Colab and load data by URL from `https://oballinger.github.io/BASC0005/data/...` and `https://storage.googleapis.com/qm2/...`.
- In sandboxes where `oballinger.github.io` is blocked, clone `https://github.com/oballinger/BASC0005` and read the same files from its `data/` folder (assessed files are in `data/assessed/`). Run Python on them with `python3 -I`.
- Fresh-runtime check in Colab: Runtime → Restart session, then Run all. Cells that change a dataframe in place, such as `set_index`, fail if re-run alone.
