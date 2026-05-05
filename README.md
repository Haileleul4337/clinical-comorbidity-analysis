# 🧬 Clinical Comorbidity Pattern Mining

## 📌 Overview
This project analyzes clinical visit data to discover hidden patterns of comorbidities and treatment relationships using association rule mining.

## 📊 Dataset
- 2,400+ anonymized clinical visit records
- Each record includes:
  - Diagnoses
  - Medications
  - Procedures
  - Age groups

## ⚙️ Methodology
- Data preprocessing for transactional format
- Frequent pattern mining using FP-Growth
- Rule generation with:
  - Minimum support: 1%
  - Confidence threshold: ≥ 50%

## 📈 Results
- Generated 176 association rules
- Achieved:
  - Max Lift: 8.48
  - Average Confidence: ~78%
- Identified strong co-occurring medical conditions and treatments

## 📊 Key Insights
- Significant comorbidity relationships detected
- Age-based segmentation improved pattern relevance
- High-lift rules revealed clinically meaningful associations

## 🛠️ Tech Stack
- Python
- Pandas
- MLxtend (FP-Growth)
- Data Visualization tools

## 📌 Impact
- Supports early disease detection
- Helps clinicians identify treatment patterns
- Improves care planning strategies

---

## 📷 Future Improvements
- Real-time clinical dashboard
- Integration with hospital systems
- Personalized patient-level insights
