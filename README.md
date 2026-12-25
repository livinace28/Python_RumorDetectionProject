📰 Twitter Rumor Detection System

A machine learning-based application developed using Python to detect and classify rumors in Twitter (now X) posts. The project analyzes tweet content and uses a trained classification model to identify potentially misleading or rumor-related information.

🚀 Features
Rumor Detection: Analyzes tweets to identify rumor-related content.
Machine Learning Classification: Uses a trained Support Vector Machine (SVM) model for tweet classification.
Text Vectorization: Converts textual data into numerical features for machine learning prediction.
User Authentication: Provides login and registration functionality.
Graphical User Interface: Offers a GUI for interacting with the rumor detection system.
Dataset-Based Training: Uses a tweet dataset for model development and evaluation.
🛠️ Technologies Used
Programming Language: Python
Machine Learning: Scikit-learn
Algorithm: Support Vector Machine (SVM)
Libraries: Pandas, NumPy, Joblib
GUI: Python GUI framework
Database: SQLite
Model Storage: Pickle and Joblib
📂 Project Structure
text
Python_RumorDetectionProject/
│
├── GUI_main.py              # Main application interface
├── Rumor_detector.py        # Rumor detection functionality
├── login.py                 # User login module
├── registration.py          # User registration module
│
├── SVM_MODEL.joblib         # Trained SVM model
├── mlmodel.pickle           # Saved machine learning model
├── vectorizer.pickle        # Trained text vectorizer
│
├── Tweet_Dataset.csv        # Tweet dataset
├── Tweet Dataset.xlsx       # Dataset in Excel format
├── evaluation.db            # SQLite database
│
├── BG.jpg                   # GUI background image
├── img1.jpg                 # Application image
├── r1.jpg                   # Application image
├── r2.jpg                   # Application image
│
└── README.md

⚙️ Installation and Setup
1. Clone the Repository
bash
git clone https://github.com/livinace28/Python_RumorDetectionProject.git

2. Navigate to the Project Directory
bash
cd Python_RumorDetectionProject

3. Install Dependencies

Install the required Python libraries:

bash
pip install pandas numpy scikit-learn joblib openpyxl


Install any additional dependencies required by the GUI implementation.

4. Run the Application

Execute the main application file:

bash
python GUI_main.py

🧠 How It Works

The project follows a machine learning-based text classification approach:

Dataset Collection: Uses a dataset containing tweets for model development.
Text Preprocessing: Processes tweet text to prepare it for classification.
Feature Extraction: Converts textual data into numerical representations using a vectorizer.
Model Training: Uses the Support Vector Machine (SVM) algorithm to train the classification model.
Prediction: The trained model analyzes input tweets and predicts their classification.
User Interaction: Users interact with the system through a graphical interface.
📊 Machine Learning Model

The project uses a Support Vector Machine (SVM) classifier for tweet classification.

Input: Tweet text.
Feature Extraction: Text vectorization.
Classification: Trained SVM model.
Output: Predicted tweet category.

The trained model and vectorizer are stored in serialized files and loaded for prediction.

🎯 Learning Outcomes

This project provided practical experience in:

Python programming and GUI development.
Machine learning and text classification.
Natural Language Processing (NLP) fundamentals.
Support Vector Machine (SVM) algorithm.
Text preprocessing and feature extraction.
Model training, serialization, and prediction.
Working with structured datasets and SQLite databases.
🔮 Future Enhancements
Integrate real-time Twitter/X data collection.
Explore advanced NLP techniques and deep learning models.
Improve classification accuracy using larger datasets.
Add model performance metrics and visualizations.
Support additional social media platforms.
Enhance the GUI and user experience.
👨‍💻 Author

livinace28

GitHub Repository: Python_RumorDetectionProject

⭐ If you find this project interesting, feel free to explore the repository!
