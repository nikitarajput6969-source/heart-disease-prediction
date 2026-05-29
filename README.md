# Heart Health Predictor AI

An advanced, AI-powered predictive diagnostics system for heart disease. This application allows users to analyze heart health using built-in datasets or custom uploads, providing real-time insights through multiple machine learning models.

## 🚀 Features

- **Dynamic Dataset Upload**: Support for custom CSV datasets with automatic preprocessing (standardization, handling missing values).
- **Multi-Model Analysis**: Utilizes Logistic Regression, Random Forest, and Support Vector Machine (SVM) for comparative diagnostics.
- **Real-Time Predictions**: Input individual patient parameters manually or select from the dataset to get instant risk assessments.
- **Advanced Visualization**: Interactive graphs including accuracy comparisons, ROC curves, and confusion matrices.
- **PDF Report Generation**: Download comprehensive diagnostic reports including dataset summaries and model performance.
- **Risk Level Classification**: Clear highlighting of risk levels (Low, Medium, High) with confidence percentages.

## 🛠️ Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **UI Components**: Tailwind CSS, Shadcn UI, Lucide React
- **Machine Learning**: `ml-random-forest`, `ml-svm`, `ml-logistic-regression`, `ml-confusion-matrix`
- **Data Processing**: `papaparse`, `mathjs`
- **Visualization**: `recharts`
- **Report Generation**: `jspdf`, `jspdf-autotable`, `html2canvas`

## 📦 Installation & Running

### Windows (Quick Start)
For Windows users, we've provided a central control file for common tasks:
- **`start.bat`**: A central menu to access all project actions (Install, Run, Test, Build).
- **`install.bat`**: Installs all required dependencies.
- **`run.bat`**: Starts the development server at [http://localhost:8080/](http://localhost:8080/).
- **`test.bat`**: Runs the project's test suite.
- **`build.bat`**: Creates a production build in the `/dist` directory.

### Manual Installation
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd heart-health-predictor-main
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

## 📋 Data Format

To upload your own data, use a **CSV file** with numerical values. The system automatically processes the data, but for the best results, follow this structure:

### **Required Structure**
- **Format**: CSV (Comma Separated Values)
- **Target Column**: The **last column** in the CSV is treated as the target (Heart Disease).
- **Values**: Numerical only (1 for Heart Disease, 0 for Healthy).
- **Preprocessing**: The system handles missing values (replaced by 0) and performs standardization (Z-score normalization) automatically.

### **Recommended Features (Cleveland Standard)**
If your dataset follows the standard clinical features, the system can provide more specific labels:

| Feature | Description | Range/Values |
| :--- | :--- | :--- |
| **age** | Patient's age | Years |
| **sex** | Gender | 1 = Male, 0 = Female |
| **cp** | Chest Pain Type | 0 to 3 (Typical, Atypical, Non-anginal, Asymptomatic) |
| **trestbps** | Resting Blood Pressure | mm Hg |
| **chol** | Serum Cholesterol | mg/dl |
| **fbs** | Fasting Blood Sugar | 1 = >120 mg/dl, 0 = <=120 mg/dl |
| **restecg** | Resting ECG | 0, 1, or 2 |
| **thalach** | Max Heart Rate | beats per minute |
| **exang** | Exercise Induced Angina | 1 = Yes, 0 = No |
| **oldpeak** | ST Depression | Numerical value |
| **slope** | ST Segment Slope | 0, 1, or 2 |
| **ca** | Major Vessels | 0 to 3 |
| **thal** | Thalassemia | 0 to 3 |
| **target** | **(Required)** Diagnosis | 1 = Heart Disease, 0 = No Disease |

### **Sample File**
A [sample_dataset.csv](file:///c:/Users/ASHIS/Desktop/heart-health-predictor-main/heart-health-predictor-main/sample_dataset.csv) is provided in the root directory as a template.

## 📄 License

This project is for educational and research purposes. Always consult a medical professional for actual clinical diagnosis.
