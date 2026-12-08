# Automated Short Answer Question (SAQ) scoring with Large Language Models

This code was used to conduct data processing and analysis for a paper titled:
"From agreement to calibration: Supervised fine-tuning of large language model scoring of short answer questions to align assessment outcomes." 
Author: Peter Yeates
Keele University School of Medicine, 2026

The purpose of paper is to investigate the potential to align an LLM with human judgement by using both few-shot learning and supervised finetuning within the context of a basic science knowledge testing exam for year 1 medical students
Owing to constraints on which models can be fine tuned, the paper compares a contemporary (at the time of writing) an unaltered model (GPT 5.6-terra) with an older model (GPT 4.1-mini) in both its unaltered state and following fine-tuning, with all model conditions tested using zero-shot and few-shot prompting.

Workbook 1: "data_prep_gpt_4.1-mini_base_and_fine_tuning.ipynb" does the following:
Ingests:
    a. short answer question responses by students along with associated faculty scores and feedback
    b. question parameters

as .csv files. Example .csv files are included to indicate headings, but data have been redacted for privacy / intellectual property.

Notebook 1 then : 
1. splits the data into training, validation and testing sets
2. bundles data with prompts +/- few shot examples within jsonl files
3. analyses the testing data using the base (GPT 4.1-mini) LLM under zero and few-shot conditions
4. fine-tunes the GPT 4.1-mini model using the training and validation datasets
5. analyses the testing data using the 4.1-mini fine-tuned LLM under zero and few-shot conditions
6. evaluates the outputs in comparison to human scoring, including impact on pass / fail categorisation

Notebook 2: "GPT5_6_inference and joint evals.ipynb" extends this work by:
7. analysing the testing data using the unaltered GPT 5.6-terra model under zero and few-shot conditions
8. reloading output data from the fine-tuned GPT 4.1-mini model under zero and few-shot conditions
9. evaluating these outputs in comparison to human scoring, including impact on pass / fail categorisation

Notebook 3: "Combined_inferential_analysis_and_revised_bootstrapping_for_sharing.ipynb"
Additional analyses during review process. These results now inform the published manuscript
Involves:
Recalculation of confidence intervals based on student-level resample
Paired differences between models
Inferential tests of differences for specified hypotheses
Inferential tests of difference between unaltered and fine-tuned models for held-back questions
rANOVA and t-test contrasts for total scores
New plot for total scores
Clopper Pearson exact binomial CIs and McNemar's tests for pass fail outcomes
Modelling of pass fail outcomes for a range of cut scores.

## Installation:
The code uses calls to OpenAI models through the OpenAI SDK. You will need an OpenAI key
Once created, save your OpenAI key in .env at the point indicated

create a virtual environment in the project folder: 
python -m venv venv

activate the environment, then:
pip install -r requirements.txt

Open: saq_fine_tuning_sharing_version.ipynb

The 3rd cell in the notebook will create a folder structure within the project directory:
"# Define required directories within cwd
required_dirs = ["data", "jsonl_files", "model_outputs", "evaluation"]"

"# Create them if they do not exist
for folder in required_dirs:
    (cwd / folder).mkdir(exist_ok=True)"

Place appropriate data into this folder and update paths as required throughout the notebook
Data should involve:
1. a main data file
2. a question parameters file
with headings as indicated in the sample .csv files

Beyond this, run cells sequentially.

# Data availability:
The original student response data cannot be shared because of privacy restrictions.
Please reference https://doi.org/10.5281/zenodo.20763469 if utilizing or publishing work based on this code.
