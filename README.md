# Python Code Chatbot – NLP-Based Problem-Solution Assistant

The **Python Code Chatbot** is an NLP-based assistant that receives a user’s programming question and returns the closest matching solution from a curated database of Python problem–solution pairs. It uses classical natural language processing steps such as token filtering, stopword removal, and lemmatization to understand user input and match it against pre-stored tasks.

This project demonstrates **practical NLP**, **problem retrieval**, and **interactive chatbot behavior** using Python and a dataset of real programming exercises.

## 1. Project Overview

The chatbot solves a key challenge:  
When beginners encounter a coding problem, they often search manually for the closest example or relevant solution. This chatbot automates that process.

It works by:

- Understanding user-written problem statements  
- Converting the text into a cleaned and normalized format  
- Comparing it against a dataset of Python problems  
- Returning the most similar existing problem and its corresponding solution  

The entire interaction happens inside a Python Jupyter Notebook, offering an interactive and beginner-friendly experience.

## 2. Key Features

### 🔹 Problem–Solution Retrieval
The chatbot matches user questions with the closest problem from a CSV dataset and prints the associated solution code.

### 🔹 Text Preprocessing (NLP)
The chatbot performs several preprocessing steps to understand user intent:

- **Removing common English stopwords**  
  Words like “the”, “is”, “in”, “to” are filtered out so the important content becomes clearer.

- **Breaking sentences into individual words**  
  The chatbot identifies words relevant to meaning and comparison.

- **Lemmatization**  
  Words are reduced to their base form.  
  *Example:*  
  - “running”, “runs”, “ran” → “run”  
  This ensures that different word forms are treated as the same concept.

### 🔹 Similarity Matching
A text-similarity function compares the processed input with all stored problems in the dataset and selects the closest match based on word overlap and meaning.

### 🔹 Interactive Loop
The chatbot continues asking for new problems until the user types `exit`.

## 3. Dataset

The dataset `dataset_ps_python_v5.csv` includes dozens of curated:

- Python problems  
- Their complete solutions  

Some examples include:

- Finding the last occurrence of an element  
- Generating all upper/lowercase combinations  
- Counting character occurrences  
- Saving and loading NumPy arrays  

These are displayed by the chatbot when the relevant query is received.

## 4. NLP Pipeline

The chatbot uses a lightweight NLP workflow:

### ✔ 1. Text Cleaning
Removes punctuation and normalizes the input so that only meaningful characters are processed.

### ✔ 2. Token Filtering
Breaks the sentence into individual words that can be compared.

### ✔ 3. Stopword Removal
Removes unnecessary English words that do not contribute to meaning.

### ✔ 4. Lemmatization
Converts words to their root form for more accurate matching.

### ✔ 5. Similarity Scoring
Compares processed text to each stored problem and identifies the closest match.

This ensures the chatbot responds with the most relevant Python solution from the dataset.

## 5. Running the Chatbot

### Step 1 — Install Dependencies
Install all required Python libraries using:

```
requirements.txt
```

### Step 2 — Open the Notebook
Launch:

```
Python_Code_Chatbot.ipynb
```

### Step 3 — Run the Notebook Cells
Execute each cell from top to bottom.  

### ✔ The chatbot starts automatically once the last cell runs successfully.

You will see:

```
Enter your problem (or type 'exit' to exit):
```

Entering a problem will return:

- The closest matching programming task  
- Its complete Python solution  

## Example Interactions

Below are a few example conversations to illustrate how the chatbot responds to different Python-related questions.

![Chatbot Example 1](figures/output_1.png)
![Chatbot Example 2](figures/output_3.png)
![Chatbot Example 3](figures/output_4.png)
![Chatbot Example 4](figures/output_5.png)


## 6. Future Enhancements

- Switch to TF-IDF or deep learning embeddings for improved matching  
- Develop GUI (Tkinter / PyQt)  
- Convert chatbot to a web API (Flask/FastAPI)  
- Add automatic dataset expansion  
- Implement fuzzy search and multi-sentence understanding  

## 7. Author

**Md. Rifat Aknda**  
AI/ML Engineer • NLP & Automation

GitHub: [rifatmilon](https://github.com/rifatmilon)  
LinkedIn: [Md. Rifat Aknda](https://www.linkedin.com/in/rifatmilon/)  
