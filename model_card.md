\# Model Card: SMS Spam Message Detector



\## 1. Project Overview



This project is an SMS message classification application developed as part of the VirtualWorks AI and Machine Learning internship.



The model classifies a text message into one of two categories:



\- \*\*HAM:\*\* A normal, legitimate message.

\- \*\*SPAM:\*\* An unwanted or potentially fraudulent message.



The application uses TF-IDF text vectorization and Logistic Regression.



\## 2. Intended Use



The model is intended for educational demonstration and experimentation with text classification.



It can classify SMS-like messages based on the language patterns learned from the training dataset.



It is not intended to replace professional spam detection systems or guarantee the safety of a message.



\## 3. Dataset



\- Dataset file: `sms\_messages.csv`

\- Dataset source: VirtualWorks internship practice dataset

\- Total records: 5,520

\- Training data: 80%

\- Testing data: 20%

\- Test records: 1,104

\- Classes: HAM and SPAM



A stratified train-test split was performed to preserve the class proportions in both sets.



The split used `random\_state=42` for reproducibility.



\## 4. Model Architecture



The model is implemented using a Scikit-learn pipeline.



\*\*Text preprocessing:\*\*

\- TF-IDF (Term Frequency–Inverse Document Frequency)

\- Lowercase text conversion



\*\*Classification algorithm:\*\*

\- Logistic Regression

\- Maximum iterations: 2,000



The complete pipeline, including the vectorizer and classifier, is saved using Joblib as `model.joblib`.



\## 5. Model Evaluation



The model was evaluated on 1,104 unseen test messages.



\### Classification Report



| Metric | HAM | SPAM |

|---|---:|---:|

| Precision | 0.986 | 0.993 |

| Recall | 0.999 | 0.918 |

| F1-score | 0.993 | 0.954 |

| Support | 946 | 158 |



\*\*Overall accuracy: 98.7%\*\*



Additional evaluation results:



\- Macro average F1-score: 0.973

\- Weighted average F1-score: 0.987



\### Interpretation



The model achieved 98.7% overall accuracy on the test dataset.



Spam precision of 99.3% indicates that most messages predicted as spam were actually spam.



Spam recall of 91.8% indicates that the model identified approximately 92% of the actual spam messages in the test set. Some spam messages were incorrectly classified as HAM.



\## 6. Limitations



1\. The model may fail to detect new spam patterns that are not represented in the training dataset.

2\. Some spam messages may be classified as HAM, as indicated by the 91.8% spam recall.

3\. The model has been evaluated on a practice dataset and may not achieve the same performance on real-world SMS traffic.

4\. Its performance on Tamil, other languages, and code-mixed messages has not been evaluated.

5\. TF-IDF primarily learns text patterns and does not independently verify URLs, sender identities, or the actual legitimacy of an offer.



\## 7. Ethical Considerations



\- Predictions should be treated as automated suggestions, not definitive judgments.

\- Users should avoid submitting private or sensitive messages.

\- The model should not be the sole basis for blocking important communications.

\- Real-world use requires additional testing, monitoring, and validation.



\## 8. Deployment



The model is deployed through a Gradio web application.



Application files:



\- `app.py` — Gradio user interface

\- `model.joblib` — trained model pipeline

\- `train\_and\_save.py` — model training script

\- `requirements.txt` — Python dependencies

\- `sms\_messages.csv` — training dataset



\## 9. Conclusion



The SMS Spam Message Detector demonstrates how machine learning and natural language processing can be used to classify text messages.



The TF-IDF and Logistic Regression pipeline achieved 98.7% test accuracy. The project also demonstrates model saving, loading, testing, and deployment through a Gradio application.

