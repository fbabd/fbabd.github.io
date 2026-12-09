---
title: "Bio-Activity Prediction of Drug Candidate Compounds Targeting SARS-CoV-2 Using Machine Learning Approaches"
authors: "F. B. Ashraf, S. Akter, S. H. Mumu, M. U. Islam, J. Uddin"
venue: "PLOS ONE"
year: 2023
date: 2023-07-01
type: journal
selected: false
paper_url: "https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0288053"
image: /images/pubs/bioactivity_2023.jpg
links:
  - name: paper
    url: "https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0288053"
  - name: code
    url: "https://github.com/fbabd/Bioactivity-against-SARS-CoV-2"
bibtex: ""   # optional: paste the BibTeX from Google Scholar here
---
The SARS-CoV-2 3CLpro protein is one of the key therapeutic targets of interest for COVID-19 due to its critical role in viral replication, various high-quality protein crystal structures, and as a basis for computationally screening for compounds with improved inhibitory activity, bioavailability, and ADMETox properties. The ChEMBL and PubChem database contains experimental data from screening small molecules against SARS-CoV-2 3CLpro, which expands the opportunity to learn the pattern and design a computational model that can predict the potency of any drug compound against coronavirus before in-vitro and in-vivo testing. In this study, Utilizing several descriptors, we evaluated 27 machine learning classifiers. We also developed a neural network model that can correctly identify bioactive and inactive chemicals with 91% accuracy, on CheMBL data and 93% accuracy on combined data on both CheMBL and Pubchem. The F1-score for inactive and active compounds was 93% and 94%, respectively. SHAP (SHapley Additive exPlanations) on XGB classifier to find important fingerprints from the PaDEL descriptors for this task. The results indicated that the PaDEL descriptors were effective in predicting bioactivity, the proposed neural network design was efficient, and the Explanatory factor through SHAP correctly identified the important fingertips. In addition, we validated the effectiveness of our proposed model using a large dataset encompassing over 100,000 molecules. This research employed various molecular descriptors to discover the optimal one for this task. To evaluate the effectiveness of these possible medications against SARS-CoV-2, more in-vitro and in-vivo research is required.
