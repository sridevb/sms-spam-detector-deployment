\# SMS Spam Message Detector — Model Deployment



A machine learning web application that classifies SMS messages as \*\*HAM (legitimate)\*\* or \*\*SPAM\*\* using TF-IDF and Logistic Regression. The application is built with Gradio.



\## Project Overview



This project was developed as part of the VirtualWorks AI and Machine Learning internship.



The application accepts an SMS message and predicts whether it is HAM or SPAM. It also handles empty and invalid input with helpful messages.



\## Model Performance



The model was evaluated using a stratified 80:20 train-test split.



| Metric | HAM | SPAM |

|---|---:|---:|

| Precision | 0.986 | 0.993 |

| Recall | 0.999 | 0.918 |

| F1-score | 0.993 | 0.954 |

| Support | 946 | 158 |



\*\*Overall test accuracy: 98.7%\*\*



The evaluation was performed on 1,104 test messages.



\## Technologies Used



\- Python

\- Pandas

\- Scikit-learn

\- TF-IDF Vectorizer

\- Logistic Regression

\- Joblib

\- Gradio



\## Project Structure



```text

gradio\_app/

│

├── app.py

├── train\_and\_save.py

├── model.joblib

├── sms\_messages.csv

├── requirements.txt

├── model\_card.md

├── README.md

│

└── screenshots/

&#x20;   ├── working.png

&#x20;   └── invalid.png

```



\## Installation and Setup



\### 1. Clone the repository



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

cd gradio\_app

```



Replace `YOUR\_GITHUB\_REPOSITORY\_URL` with your actual repository URL.



\### 2. Create a virtual environment



```bash

python -m venv .venv

```



\### 3. Activate the environment



For Windows PowerShell:



```powershell

.\\.venv\\Scripts\\Activate.ps1

```



\### 4. Install dependencies



```bash

pip install -r requirements.txt

```



\## Run the Application



Make sure `model.joblib` is present in the project folder.



Start the Gradio application:



```bash

python app.py

```



Open the local URL displayed in the terminal, usually:



```text

http://127.0.0.1:7860

```



Enter an SMS message and submit it to receive the prediction.



\## Retrain the Model



To train the model again using the provided dataset, run:



```bash

python train\_and\_save.py

```



The script trains a TF-IDF and Logistic Regression pipeline, prints its classification report, and saves the trained model as `model.joblib`.



\## Application Screenshots



\### Successful Prediction



!\[Working application](screenshots/working.png)



\### Invalid Input Handling



!\[Invalid input handling](screenshots/invalid.png)



\## Limitations



\- Some spam messages may be incorrectly classified as HAM.

\- The model was evaluated on a practice dataset, so real-world performance may differ.

\- New spam patterns may not be recognized.

\- The model has not been evaluated comprehensively on multilingual or code-mixed messages.



\## Model Documentation



See \[model\_card.md](model\_card.md) for the model details, evaluation results, intended use, and limitations.



\## Disclaimer



This project is intended for educational purposes and should not be treated as a fully reliable security or spam-filtering system.

