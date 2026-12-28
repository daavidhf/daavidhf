# Hi, I'm David

I'm a biomedical engineer from Barcelona, now doing the MSc in Health Data Science at Universitat Rovira i Virgili (URV). I also have a degree in industrial electronics and automatic control, both from UPC.

At IBEC I spent ten months analysing respiratory signals from ICU patients, and that work became a paper at IEEE EMBC 2026, with me as second author. Last summer I maintained and repaired medical equipment at Hospital de Sant Pau. What I like most is clinical data in its different forms: notes, signals, images and survival times.

**I'm looking for a Master's internship** in pharma, MedTech or digital health, of 6 months or more, where I could also do my Master's thesis. If that fits your team, write to me at hidalgo.fabregas.david@gmail.com or on [LinkedIn](https://www.linkedin.com/in/david-hidalgo-fabregas).

## Projects

Most of these come from the Master's. Each README explains the method, the limitations and, in team projects, who I worked with.

### Machine learning and deep learning

- [Coronary risk API](https://github.com/daavidhf/chd-classifier-api): give it a patient's data and it returns their 10-year risk of coronary heart disease. Logistic regression served with FastAPI and Docker.
- [Arrhythmias in ECG signals](https://github.com/daavidhf/ecg-arrhythmia-deep-learning): an RNN and an LSTM that classify heartbeats. The LSTM did better, with a macro F1 of 0.944 on new beats from known patients.
- [COVID-19 in lung CT](https://github.com/daavidhf/covid-ct-unet-segmentation): a U-Net-like network that outlines infected tissue (Dice 0.834, splitting the data by slice).
- [Alzheimer's and semantic networks](https://github.com/daavidhf/alzheimer-semantic-network-classifier): can the way people list words tell patients from healthy controls? Graphs, community detection and a Random Forest.
- [Breast tumor classifiers](https://github.com/daavidhf/breast-cancer-classifier-comparison): four models compared. SVM and logistic regression tied, and we chose the one that is easier to explain.
- [Cardiac patient clustering](https://github.com/daavidhf/cardiac-risk-patient-clustering): do 303 patients form groups that match their diagnosis? Only partly.

### Biostatistics and clinical data

- [Lung cancer trial](https://github.com/daavidhf/lung-cancer-survival-analysis): survival and multi-state models in R for 850 patients. Median survival was 13.8 months with atezolizumab and 9.6 with docetaxel.
- [Undiagnosed kidney disease](https://github.com/daavidhf/ckd-diagnostic-gap): in a US health survey, about 74% of the adults at high risk did not know it.
- [Smoking and pneumonia](https://github.com/daavidhf/mimic-pneumonia-smoking-mortality): is smoking linked to mortality in MIMIC-III admissions? Many smokers only show up in the text of the discharge summaries.
- [Heart failure in clinical notes](https://github.com/daavidhf/mimic-heart-failure-lvef): SQL and regex to find the ejection fraction in MIMIC-III notes and classify patients with it.

### HPC and reproducible pipelines

- [SLURM orchestrator](https://github.com/daavidhf/hpc-slurm-orchestrator): finds its own tasks, runs them in parallel on a cluster and merges the results when all of them finish.
- [Sequence alignment pipeline](https://github.com/daavidhf/BioInfo-SeqAnalysis): DNA alignment written from scratch and automated with Snakemake.

## Tools I use

Python (scikit-learn, PyTorch, TensorFlow/Keras, pandas), R (tidyverse, Quarto), SQL, Docker, FastAPI, Git, Linux, SLURM, Snakemake and AWS.

I speak Spanish and Catalan, work in English and get by in German.
