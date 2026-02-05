# 📄 Resume / Candidate Screening System  
**Machine Learning Task 3 – Future Interns (2026)**

---

## 📌 Project Overview

Hiring teams often receive hundreds of resumes for a single job opening.  
Manually reviewing resumes is time-consuming, inconsistent, and error-prone.

This project implements a **Machine Learning–based Resume Screening System** that automatically:

- Processes unstructured resume text using NLP  
- Extracts relevant skills  
- Compares resumes with a job description  
- Ranks candidates based on role relevance  
- Identifies missing or required skills  

The system acts as a **decision-support tool** for recruiters and HR teams.

---

## 🎯 Objective

To build an NLP-based machine learning system that can:

- Read and preprocess resume text  
- Extract skills and keywords  
- Match resumes against a job description  
- Rank candidates based on similarity score  
- Highlight skill gaps  

---

## 🧠 Concepts & Techniques Used

- Natural Language Processing (NLP)  
- Text cleaning & preprocessing  
- Skill extraction  
- TF-IDF vectorization  
- Cosine similarity  
- Resume scoring & ranking  
- Explainable machine learning  

---

## 🛠️ Tools & Technologies

- **Language:** Python  
- **Platform:** Google Colab / Jupyter Notebook  
- **Libraries Used:**
  - pandas  
  - numpy  
  - nltk  
  - spaCy  
  - scikit-learn  

---

## 📁 Dataset Used

### Resume Dataset (Kaggle)

**Source:**  
https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset  

**Dataset Structure:**


**Important Columns:**

| Column Name | Description |
|------------|------------|
| `Resume_str` | Resume text (unstructured) |
| `Category` | Job role category |

---

## ⚙️ System Workflow

1. Upload and load resume dataset  
2. Clean and preprocess resume text  
3. Provide a target job description  
4. Extract skills using NLP  
5. Convert text to vectors using TF-IDF  
6. Calculate similarity using cosine similarity  
7. Rank candidates based on match score  
8. Identify missing skills for each candidate  

---

## 🧪 Machine Learning Logic

- **Vectorization:** TF-IDF  
- **Similarity Metric:** Cosine Similarity  

This approach is lightweight, explainable, and widely used in real-world resume screening systems.

---

## 📊 Sample Output
<img width="614" height="90" alt="image" src="https://github.com/user-attachments/assets/98e4c9ad-560d-497f-adf2-723c96a56173" />

---

## ✅ Key Features Implemented

✔ Resume text cleaning & preprocessing  
✔ Skill extraction using NLP  
✔ Job description parsing  
✔ Resume-to-role similarity scoring  
✔ Candidate ranking based on role fit  
✔ Skill gap identification  
✔ Explainable ML output  

---

## 🚀 How to Run the Project

1. Open Google Colab  
2. Upload `Resume.zip`  
3. Run all notebook cells from top to bottom  
4. View ranked candidates and skill gap analysis  

---

## 📈 Applications

- Resume screening automation  
- HR analytics tools  
- Recruitment platforms  
- HR-tech startups  
- Campus placement systems  

---

## 🎤 Explanation for Recruiters / Evaluators

> This project uses NLP and machine learning to automatically screen resumes.  
> It preprocesses resume text, extracts skills, compares resumes with a job description using TF-IDF and cosine similarity, ranks candidates based on relevance, and identifies missing skills to support recruiter decision-making.

---

## Acknowledgement

I would like to thank **Future Interns** for providing this industry-oriented Machine Learning task.  
I also acknowledge **Kaggle** and the open-source community for the resume dataset and libraries such as pandas, NLTK, spaCy, and scikit-learn that supported this project.

---

## Conclusion

This project successfully implements an NLP-based resume screening system that cleans resume text, extracts skills, matches resumes with a job description using TF-IDF and cosine similarity, ranks candidates, and identifies skill gaps.  
It demonstrates how machine learning can support recruiters by improving efficiency and decision-making in the hiring process.


