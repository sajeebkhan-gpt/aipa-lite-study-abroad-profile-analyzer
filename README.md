# AIPA Lite –  Study Abroad Profile Analyzer

AIPA Lite is a multi-agent AI system that helps students plan their study-abroad journey by analyzing their profile, ranking countries, and matching scholarships.  
This project was originally built for the Google AI Agents Intensive Capstone.

## ✨ Features

- Profile analysis (academic, language, budget, overall readiness)
- Country ranking using weighted fit scores (Germany, South Korea, Malaysia, Japan, Canada, UK)
- Scholarship matching (e.g., DAAD, KAIST GKS, MIS Malaysia)
- Gradient bar chart and radar chart visualizations
- Auto-generated PDF report and JSON export
- Fully reproducible Kaggle Notebook implementation

## 📂 Project Structure

- `AIPA_Lite_Study_Abroad_Profile_Analyzer.ipynb` – main notebook with all agents, logic and visualizations  
- `AIPA_Report.pdf` – generated summary report  
- `AIPA_LITE_OUTPUT.json` – structured output (scores, rankings, scholarships, summary)  
- `images/` – (optional) screenshots used in the README or writeups  

## 🧠 Tech Stack

- Python  
- Pandas, NumPy  
- Matplotlib  
- FPDF  
- JSON  

## 🚀 How to Run

1. Open the notebook in Jupyter / VS Code / Google Colab / Kaggle.  
2. Run all cells from top to bottom.  
3. Adjust the input profile dictionary to test different students.  
4. Generated outputs (`AIPA_Report.pdf` and `AIPA_LITE_OUTPUT.json`) will appear in the working directory.

## 🎯 Future Improvements

- Add more countries and scholarships  
- University-level recommendation agent  
- Web UI using Flask/Gradio  
- Gemini-powered explanation agent  
- Cloud deployment (e.g., Cloud Run)

## 👤 Author

**Sajeeb Khan**  
Aspiring Data Scientist & AI Engineer | Passionate about ML, analytics & agentic AI systems.
