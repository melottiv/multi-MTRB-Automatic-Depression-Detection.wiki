# Project Requirements

The project requirements depend on the number of students working together.

## Experimental requirements

| Requirement | Group of 2 | Group of 3 |
|---|---|---|
| Model implementation | Multi-MTRB architecture | Multi-MTRB architecture |
| Input encoders | MT5 and RoBERTa | MT5 and RoBERTa |
| Baselines | At least one single-encoder baseline | Both single-encoder baselines |
| MIL strategies | Reproduce the pooling strategy proposed in the paper | Original pooling strategy and at least one alternative |
| Model extensions | At least 1 | At least 2 |
| Hyperparameter tuning | Grid Search or manual search | Grid Search or Optuna |
| Experimental repetitions | At least 3 random seeds, where applicable | At least 3 random seeds, where applicable |
| Statistical analysis | Mean and standard deviation | 95% confidence intervals and statistical comparisons |
| Ablation studies | At least 1 | At least 2 |
| Error analysis | Analysis by class | Analysis by class and additional error patterns |
| HPC usage | Required | Required |

## General requirements

### Model implementation

You are expected to implement a model inspired by the Multi-MTRB architecture described in the original paper.

The implementation should include:

- **MT5:** pretrained text encoder.
- **RoBERTa:** pretrained language model.
- **Multiple Instance Learning (MIL):** mechanism for aggregating information from multiple instances belonging to the same interview.
- **Classification layer:** final prediction of the depressed or non-depressed class.

You should carefully analyse the original paper to understand the architecture, the role of each component and how the different representations are combined.

The objective is to reproduce the proposed approach as faithfully as possible, while documenting any implementation differences caused by missing details, computational constraints or unavailable resources.

### Baseline models

You must implement appropriate baseline models to assess the contribution of the proposed architecture.

At a minimum, investigate:

- MT5-based model without the integration of RoBERTa.
- RoBERTa-based model without the integration of MT5.
- Combined MT5 and RoBERTa architecture.

Where appropriate, use the same preprocessing, data partitions and evaluation protocol to ensure a fair comparison.

### Multiple Instance Learning

A central objective of the project is to investigate how Multiple Instance Learning can be used for depression detection from clinical interviews.

An interview should be represented as a bag of instances, rather than treating each segment as an independent classification sample.

You should investigate and document:

- How interviews are divided into instances (e.g. sentences or groups of utterances).
- How instances are encoded and represented.
- How information from multiple instances is aggregated.
- How the final interview-level prediction is obtained.

Groups of three must additionally investigate at least one alternative MIL strategy, such as a different pooling mechanism or attention-based aggregation.

### Dataset preparation and data splitting

Use the **DAIC-WOZ dataset** for all experiments.

The dataset contains 189 clinical interviews, each corresponding to a different participant. Each interview includes a transcript of the interaction between the participant and a virtual interviewer (Ellie).

The target is binary depression classification at the participant level, based on the PHQ-8 questionnaire. The commonly used threshold is a PHQ-8 score of 10 or higher for the depressed class.

You must document the preprocessing pipeline, including:

- Transcript loading and preprocessing.
- Identification and extraction of participant utterances.
- Handling of missing or invalid utterances.
- Interview segmentation.
- Construction of bags and their corresponding participant-level labels.
- Handling of class imbalance, if necessary.

**Official data partitions**

The standard DAIC-WOZ release provides the following partitions:

| Partition | Number of participants | Intended use |
|---|---:|---|
| Training | 107 | Model training and hyperparameter tuning |
| Development | 35 | Independent final evaluation |
| Test | 47 | Not used in the standard evaluation, as depression labels are not normally publicly available |

The recommended evaluation protocol is:

1. Use the official training partition for model training and hyperparameter tuning, using 5-fold cross-validation.
2. Select the best hyperparameters using only the training partition.
3. Retrain the selected model using the complete training partition.
4. Evaluate the final model on the official development partition, which must remain untouched during training and hyperparameter selection.

The official test partition must not be used unless a version with verified ground-truth labels is explicitly available. If such a version is used, clearly document its source and the evaluation protocol.

**Important:** All instances belonging to the same participant must remain in the same data partition. Never split individual utterances or segments independently across training, validation and development sets, as this would introduce data leakage.

The same participant-level partitions and evaluation protocol must be used for all model configurations being compared.

### Hyperparameter tuning and model evaluation

Hyperparameter tuning should investigate the parameters that have the greatest impact on model performance.

Examples include:

- Learning rate.
- Batch size.
- Number of training epochs.
- Maximum sequence length.
- Number of instances per bag.
- MIL pooling parameters.
- Classification threshold.

Use **5-fold cross-validation on the official training partition** for hyperparameter selection. The official development partition must not be used for tuning or model selection.

For models that require preprocessing steps that learn parameters from data (e.g. feature normalization or dimensionality reduction), these operations must be fitted independently within each training fold.

The classification threshold must also be selected using training data only, for example through cross-validation. Never optimize the threshold on the development partition.

After hyperparameter selection, retrain the model on the complete training partition and evaluate it on the official development partition.

Report performance using appropriate classification metrics, including:

- Accuracy.
- Precision and recall.
- F1-score.
- ROC-AUC.
- Confusion matrix.

Pay particular attention to class imbalance: accuracy alone is not sufficient to assess model performance.

The development partition is relatively small (35 participants). Results should therefore be interpreted cautiously, and uncertainty estimates should be reported where appropriate.

For confidence intervals, consider bootstrap resampling at the participant level. Avoid treating cross-validation fold scores as independent observations when computing confidence intervals.


### Model extensions and ablation studies

Beyond reproducing the original architecture, you are expected to investigate at least one meaningful extension of the proposed approach.

Possible directions include:

- Alternative pretrained language models.
- Different MIL pooling strategies.
- Attention-based instance aggregation.
- Different interview segmentation strategies.
- Alternative ways of combining MT5 and RoBERTa representations.
- Different strategies for handling variable numbers of instances.

Ablation studies should investigate the contribution of individual model components.

Examples include:

- Removing one of the two pretrained encoders.
- Comparing single-encoder and combined representations.
- Removing or replacing the MIL component.
- Comparing different pooling mechanisms.
- Investigating the contribution of attention mechanisms, if implemented.

Each experiment should address a specific research question. Avoid implementing multiple architectural variations without a clear motivation.

### Statistical analysis and error analysis

Results should be analysed beyond aggregate performance metrics.

At a minimum, investigate:

- Differences in performance between depressed and non-depressed participants.
- False positives and false negatives.
- Confusion matrices.
- Variability across experimental repetitions.

Groups of three should additionally investigate confidence intervals and statistical comparisons between relevant model configurations.

Try to understand which types of interviews or instances are more challenging for the model and whether particular architectural choices affect prediction errors.

## Experimental design and reporting

Every experiment must have a clear motivation and a specific objective.

The project can follow one of two main directions:

1. **Reproduction:** replicate the architecture and experimental results described in the original paper as faithfully as possible.
2. **Extension:** use the original architecture as a starting point to investigate meaningful alternatives or improvements.

A successful project does not necessarily require outperforming the original paper. A rigorous reproduction or a well-designed negative result is also a valid outcome.

Avoid running all possible combinations of encoders, pooling strategies and hyperparameters without a clear experimental rationale.

The final report should include:

- A description of the dataset and preprocessing pipeline.
- An explanation of the implemented architecture.
- Justification of the main experimental choices.
- Description of the baseline models.
- Experimental results and appropriate evaluation metrics.
- Statistical analysis and uncertainty estimates.
- Ablation studies and model comparisons.
- Error analysis.
- Comparison with the original paper.
- Limitations of the proposed approach.

Reproducibility is essential: document random seeds, hyperparameters, data partitions, preprocessing choices and software versions.

**All experiments must be performed on the university HPC cluster.**