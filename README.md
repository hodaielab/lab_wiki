# Hodaie Lab Wiki

Internal knowledge base for the Hodaie Lab, Krembil Brain Institute (UHN / University of Toronto), led by Dr. Mojgan Hodaie.

This wiki is where we document how we work: pipelines, data conventions, analysis practices, and onboarding. If you had to figure something out the hard way, write it down here so the next person doesn't have to.

> **Status:** living document. Last reviewed: `[YYYY-MM-DD]` by `[name]`.

---

## 1. What we do

The lab studies the brain mechanisms of pain and neurosurgical outcomes, with a focus on trigeminal neuralgia (TN) and related conditions. Our work combines:

- **Diffusion MRI**: tractography and tractometry (e.g., MRtrix3, AFQ-style along-tract profiling) of the trigeminal nerve and brainstem pathways
- **Structural and radiomic imaging**: volumetry, shape and intensity features, left/right asymmetry analyses
- **MEG / functional connectivity**
- **Statistics and machine learning**: group comparisons, nonparametric and permutation approaches, predictive modelling with interpretability
- **Clinical and narrative data**: linking imaging with clinical covariates and patient-reported outcomes

---

## 2. How this wiki is organized

| Section | What lives there |
|---|---|
| **Getting Started** | Accounts, access, onboarding checklist, who to ask |
| **Data** | Cohorts, folder structure, naming and BIDS conventions, ID linking rules |
| **Pipelines** | Step-by-step docs for each imaging and analysis pipeline |
| **Analysis & Stats** | Standard analysis practices, model choices, multiple-comparison policy |
| **Code & Environments** | Repos, environments, containers, cluster usage |
| **Projects** | One page per active project: goal, status, owners, key files |
| **Writing & Presentations** | Manuscript workflow, abstract deadlines, figure standards |
| **Troubleshooting** | Known errors and fixes |

---

## 3. Getting started (new members)

- [ ] Complete **TCPS 2** research ethics training and upload the certificate to `[location]`
- [ ] Complete required UHN privacy and security training
- [ ] Request access to lab storage, compute, and the code organization: `[how / who]`
- [ ] Set up your environment following **Code & Environments**
- [ ] Read the **Data Handling and Privacy** section below before touching any patient data
- [ ] Introduce yourself at the next lab meeting: `[day / time / location]`

---

## 4. Data handling and privacy

Patient data is sensitive. These rules are non-negotiable:

1. **Never** store identifiable data (names, MRNs, dates of birth) alongside analysis outputs.
2. Work with **study/participant IDs** only. The ID-to-MRN linking key lives in `[secure location]` and is accessible to `[roles]` only.
3. Do not copy patient data to personal laptops, personal cloud storage, or email. Use approved UHN systems only: `[list]`.
4. Do not paste patient-level data into external tools, including AI assistants, unless your project's approved data-use agreement explicitly permits it.
5. Share figures and tables only after confirming they contain no identifiers or small-cell counts that could re-identify someone.

Questions about what is allowed go to `[privacy contact / PI]` before you act, not after.

---

## 5. Data conventions

- **Layout:** follow BIDS where possible: `sub-<ID>/ses-<ID>/<modality>/`
- **Derivatives:** pipeline outputs go in a `derivatives/<pipeline>-<version>/` folder, never mixed with raw data
- **Naming:** `sub-0001`, zero-padded; no spaces; lowercase modality labels
- **Versioning:** every derivative folder records the software versions, container tags, and script commit used to produce it
- **Cohorts:** each cohort has a page under **Data** listing inclusion criteria, N, acquisition parameters, and known quirks

---

## 6. Pipelines

Each pipeline page should follow the same template:

```
# Pipeline name
Purpose:
Inputs:
Outputs:
Software + versions:
Run command / script:
QC checks (what to look at, what "bad" looks like):
Known issues:
Owner + last verified date:
```

Current pipelines (link each to its page):

- Preprocessing and registration of anatomical modalities into DWI space
- Trigeminal nerve tractography and tractometry
- Brainstem tractography (7T and clinical-field data)
- Radiomic asymmetry analysis
- MEG connectivity
- ML classification / prediction workflows
- `[add]`

**QC is part of the pipeline.** A run is not finished until QC is documented.

---

## 7. Analysis standards

- **Pre-specify** primary hypotheses and outcome measures before looking at results; label everything else as exploratory.
- **Use more than one family of methods.** Don't rely on a single regression/GLM. Corroborate findings with approaches such as nonparametric tests, permutation or cluster-permutation inference, ML models with cross-validation, and clustering where appropriate.
- **Correct for multiple comparisons** (FDR or permutation-based family-wise control) and report which you used.
- **Report effect sizes with uncertainty**, not only p-values.
- **Cross-validation hygiene:** all preprocessing, feature selection, and tuning happen inside the training folds. No leakage.
- **Random seeds** are fixed and recorded.
- **Sample sizes are small.** State limitations plainly; prefer simple, interpretable models first.

---

## 8. Code and reproducibility

- All analysis code lives in version-controlled repos: `[org / repo list]`
- One repo or one clearly named folder per project; a top-level `README` that says how to run it
- Use pinned environments (`environment.yml` / `requirements.txt` / container) so results can be regenerated
- Scripts take paths and parameters as arguments or a config file; no hard-coded personal paths
- Notebooks are for exploration; anything that feeds a figure or table in a paper must be a script that runs end to end
- Name outputs with the script version that produced them; don't silently overwrite

---

## 9. Projects

One page per project with:

- Goal and key question
- Cohort and N
- Owners and collaborators
- Current status and next step
- Key scripts, data locations, and figure/table provenance
- Target venue and deadline, if any

Keep this current. A stale status line is worse than none.

---

## 10. Contributing to the wiki

1. Find the right section; if none fits, ask before creating a new one.
2. Use the page templates above.
3. Write for someone joining the lab six months from now.
4. Date your edits and add your name to the page's owner line.
5. Fix or flag broken instructions the moment you find them.
6. Never put credentials, tokens, or identifiable patient information in the wiki.

---

## 11. Who to ask

| Topic | Contact |
|---|---|
| General / PI | Dr. Mojgan Hodaie |
| Data access and privacy | `Yuko` |
| Compute and environments | `JP,Jerry,Tim` |
| Imaging pipelines | `JP,Yuko,Jerry` |
| Statistics / ML | `JP,Jerry` |
| Wiki maintenance | `JP,Jerry` |

---

## 12. Acknowledgements and citation

If you use lab pipelines or data in a publication, cite `[relevant papers]` and acknowledge `[funding sources]`. Check the project page for any required author or acknowledgement language.
