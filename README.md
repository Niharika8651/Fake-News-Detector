# Fake News Detection

## Overview
Fake news spreads rapidly across digital platforms and can significantly impact public opinion. This project builds a machine learning system that detects whether a news article is **real or fake** based on its **title and author information**.

The model is trained using **Natural Language Processing (NLP)** techniques and deployed using a **Flask web application**, allowing users to input news information and get predictions instantly.

## Features
- Detects **Fake vs Real news**
- Uses **Machine Learning and NLP**
- **Flask-based web application**
- **Logistic Regression classification model**
- **TF-IDF vectorization for text processing**
- Interactive **HTML and CSS frontend**

## Tech Stack

### Programming Language
- Python

### Machine Learning & NLP
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression

### Web Framework
- Flask

### Data Processing
- Pandas
- NumPy

### Frontend
- HTML
- CSS

## Project Structure
```
Fake-News-Detection
│
├── Documentation
│   ├── fakeNewsDetectionReport.pdf
│   └── projectTimeline.jpg
│
├── Fake_New_Detection_Code
│   ├── app.py
│   ├── SavedLogisticRegressionCode.ipynb
│   ├── logisticRegressionSavedModelTitleAuthor.pkl
│   ├── vectorizer.pkl
│   ├── train.csv
│   │
│   ├── templates
│   │   ├── index.html
│   │   ├── fake.html
│   │   └── real.html
│   │
│   └── static
│       ├── style.css
│       ├── bird.jpg
│       └── hr.png
│
├── Used_Machine_Learning_Model
│   └── Saved_LogisticRegression_TitleAuthor_Model.ipynb
│
├── Unused_Machine_Learning_Models
│   ├── Passive_Aggressive_Classifier_Model
│   └── RNN_Model
│
├── Output
│   ├── HomePage.png
│   ├── RealNewsPredictedPage.png
│   └── fakeNewsPredictedPage.png
│
└── README.md
```

## Machine Learning Model
The fake news detection system uses **Logistic Regression** as the primary classification algorithm.

### Feature Extraction
- TF-IDF Vectorization

### Input Features
- News Title
- Author

### Output
- Fake News
- Real News

## Web Application
This project includes a **Flask web application** where users can:

1. Enter a **news title**
2. Enter the **author name**
3. Submit the form
4. Receive a prediction showing whether the news is **Real or Fake**

## Application Screenshots

### Home Page
![Home Page](Output/HomePage.png)

### Real News Prediction
![Real News Prediction](Output/RealNewsPredictedPage.png)

### Fake News Prediction
![Fake News Prediction](Output/fakeNewsPredictedPage.png)

## Installation

Navigate to the project folder:

```bash
cd Fake-News-Detection/Fake_New_Detection_Code
```

Install required dependencies:

```bash
pip install flask pandas scikit-learn numpy
```

## Run the Application

Start the Flask server:

```bash
python app.py
```

Then open your browser and go to:

```
http://127.0.0.1:5000
```

## Model Training
The model training process is implemented in the notebook:

```
Saved_LogisticRegression_TitleAuthor_Model.ipynb
```

Training steps include:

1. Data preprocessing  
2. Text cleaning  
3. TF-IDF vectorization  
4. Logistic Regression training  
5. Saving the trained model using pickle  

Saved files generated after training:

- `logisticRegressionSavedModelTitleAuthor.pkl`
- `vectorizer.pkl`

## Experimental Models
This repository also includes additional models that were experimented with but not used in the final system.

### Passive Aggressive Classifier
Located in:

```
Unused_Machine_Learning_Models/Passive_Aggressive_Classifier_Model
```

### RNN Model
Located in:

```
Unused_Machine_Learning_Models/RNN_Model
```

## Future Improvements
- Use **BERT or Transformer-based models**
- Include **full news article text detection**
- Deploy the application on **cloud platforms**
- Create a **REST API**
- Build a **React-based frontend**

