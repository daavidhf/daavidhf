# Hi, I'm David

I'm a Master's student in Health Data Science at URV, and a graduate of a dual BSc in Biomedical Engineering and Industrial Electronics and Automatic Control Engineering at UPC, in Barcelona.

I'm a multidisciplinary engineer who combines biomedical systems knowledge with advanced data analytics. I'm currently developing machine learning pipelines and data workflows for clinical applications as part of my master's coursework, and I have foundational knowledge of cloud architectures on AWS. I'm passionate about applying AI to improve healthcare, with earlier disease detection and personalized treatments.

I worked with respiratory signals from ICU patients as an intern at IBEC, which led to a paper at IEEE EMBC 2026 (second author), and with medical equipment as a technician at Hospital de Sant Pau.

**I'm looking for a Master's internship** in pharma, MedTech or digital health under a university agreement, ideally of 6 months or more and combined with my Master's thesis.

I speak Spanish and Catalan, work in English and get by in German (B1).

You can reach me at hidalgo.fabregas.david@gmail.com or on [LinkedIn](https://www.linkedin.com/in/david-hidalgo-fabregas).

## Projects

Most of these come from the Master's.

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
- [Orthodontic measurements in children](https://github.com/daavidhf/orthodontic-mixed-models): 27 children measured from age 8 to 14. Logistic, Poisson, ordinal and mixed models in R, and multiple imputation of missing data.

### HPC and reproducible pipelines

- [SLURM orchestrator](https://github.com/daavidhf/hpc-slurm-orchestrator): finds its own tasks, runs them in parallel on a cluster and merges the results when all of them finish.
- [Sequence alignment pipeline](https://github.com/daavidhf/BioInfo-SeqAnalysis): DNA alignment written from scratch and automated with Snakemake.

## Tools I use

Python (scikit-learn, PyTorch, TensorFlow/Keras, pandas), R (tidyverse, Quarto), SQL, Docker, FastAPI, Git, Linux, SLURM, Snakemake and AWS.
