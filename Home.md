# Automatic Depression Detection

This project focuses on automatic depression detection from clinical doctor-patient interviews using a Multi-MTRB architecture combining MT5, RoBERTa and Multiple Instance Learning (MIL), based on Zhang et al. (2025).

## Getting started

1. **HPC access:** Complete the [HPC onboarding](https://ailb-hpc.ing.unimore.it/coldfront/onboard).
2. **Course enrollment:** Log in to [ColdFront](https://ailb-hpc.ing.unimore.it/coldfront/), go to Course Enrollment and select AI for Bioinformatics. This grants access to the Unix group `ai4bio2026`, the shared directory `/work/ai4bio2026` and the corresponding SLURM account.
3. **Project guidelines:** Read the [Project Requirements](https://github.com/melottiv/multi-MTRB-Automatic-Depression-Detection/wiki/Project-Requirements) and follow the instructions in the other Wiki pages.

### DAIC-WOZ Dataset (Unofficial Source)

Since we have not yet received a response to our request for access to the official dataset, an unofficial copy has been temporarily made available to allow project development to proceed.

The dataset is stored in the shared file system at:

```bash
/work/ai4bio2026/daic-woz
```

**Important:** This is an unofficial source and should be considered temporary. Once access to the official dataset is granted, we will verify the consistency of the two versions and make any necessary adjustments to the data and project configuration.

Please keep this limitation in mind when working with the dataset.

## Project resources

- [**Original paper:** Zhang et al. (2025), *Optimizing depression detection in clinical doctor-patient interviews using a multi-instance learning framework*](https://www.nature.com/articles/s41598-025-90117-w).
- [DAIC-WOZ dataset](https://dcapswoz.ict.usc.edu/)
- [MT5](https://huggingface.co/google/mt5-base)
- [RoBERTa](https://huggingface.co/FacebookAI/roberta-base)
- [HPC documentation](https://ailb-hpc.ing.unimore.it/coldfront/documentation)

All project instructions and technical details are provided in this Wiki.