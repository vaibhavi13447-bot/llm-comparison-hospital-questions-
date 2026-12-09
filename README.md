🏥 Hospital Patient Experience Analytics & Few-Shot AI Classification 🤖

Repository Name: hospital-patient-experience-ai-dashboard

Repository Description: 🩺 End-to-end healthcare analytics project combining Few-Shot Prompt Engineering for patient feedback classification with an interactive Excel KPI & SLA Dashboard analyzing 100 clinical interactions. 📊✨

📋 Project Overview

Healthcare institutions generate massive volumes of qualitative patient feedback and clinical handover dialogues daily. This repository bridges Prompt Engineering (AI & ML) and Healthcare Operations Analytics by:

Automating Sentiment & Experience Classification: Using Few-Shot Prompting to instruct an LLM to act as a Hospital Patient Experience Analyst, accurately categorizing patient feedback with logical reasoning.

Visualizing Operational Bottlenecks: Transforming a 100-record clinical interaction dataset (Hospital_100_Patients_ML_Dataset.csv) into an executive-ready Excel Dashboard (Hospital_Patient_Experience_Dashboard.xlsx) tracking SLA compliance, department performance, shift trends, and nurse-doctor communication styles.

🧠 Part 1: Few-Shot Prompt Engineering (few_shot_lab.docx)

To classify unstructured patient feedback without fine-tuning a model, a Few-Shot Learning approach was designed and tested across structured prompt variations.

🎯 Prompt Design Highlights

Role Assignment (Prompt 1): Instructs the AI to "Act as a hospital patient experience analyst" to anchor clinical tone and domain context, compared against a direct few-shot baseline (Prompt 2).

In-Context Examples: Provides 3 clear labeled examples (Positive & Negative) covering doctor communication, waiting times, and staff behavior.

Test Case: Evaluates "The nursing staff did not respond to my call on time."

Output: Correctly classifies the feedback as Negative and extracts the operational root cause (delayed call-bell response impacting patient care).

📊 Part 2: Hospital Patient Interaction & Experience Dashboard (Hospital_Patient_Experience_Dashboard.xlsx)

Using the Hospital_100_Patients_ML_Dataset.csv dataset (spanning 01 Jan 2026 to 24 Dec 2026), a multi-tab Excel workbook was engineered to monitor hospital service quality.

🗂️ Workbook Architecture

Dashboard: Executive visual summary featuring 12 KPI cards, donut charts, stacked bar charts, time-series trends, and auto-calculated key insights.

Analysis: Structured summary tables and aggregation formulas powering the dashboard visuals across shifts, quarters, days of the week, departments, scenarios, SLA bands, and opening communication styles.

Data: Cleaned 100-record clinical interaction dataset with engineered flags, dialogue word counts, and sentiment target labels.

Notes & Dictionary: Comprehensive data dictionary defining all schema fields, SLA bands, priority scoring rules, and analytical notes.

📈 Key Dashboard Metrics & Insights

Total Records: 100 unique patient interactions across 20 distinct clinical scenarios and 9 hospital departments.

Negative Experience Rate: 55.0% (55 flagged interactions), with Morning shifts handling 50% of total volume (60% negative rate in Morning & Evening shifts vs. 40% in Afternoon).

Priority Paradox: Medium-priority issues recorded a higher negative signal (66.7%) than High-priority issues (45.5%), showing that routine operational delays heavily impact patient satisfaction.

Service Level Agreements (SLA): Average target SLA is 20.3 minutes (ranging from strict 5-minute emergency/call-bell windows to 60-minute follow-ups).

Departmental Hotspots: Nursing Operations handled the highest volume (20 records), while 4 of 9 departments (Diagnostics & Lab, Environmental Services, Pharmacy & Nursing, and Food & Nutrition Services) showed a 100% negative signal rate on logged incidents.

Communication Protocols: 100% compliance across both Patient_Informed_Flag and Structured_Handover_Flag, with average nurse-doctor dialogue length of 271.9 words and issue summaries averaging 13.8 words.

🗃️ Dataset Schema (Hospital_100_Patients_ML_Dataset.csv)

The Excel data model tracks the following core dimensions and metrics:

Column Category

Key Fields Included

Identifiers & Time

Record_ID, Interaction_Date, Month, Quarter, Day_of_Week, Is_Weekend, Shift

Clinical Scenario

Scenario, Variant, Main_Domain, Sub_Category_1, Sub_Category_2, Responsible_Department

Priority & SLA

Priority_Level (High/Medium), Priority_Score (1–2), Target_SLA_Minutes (5–60 min)

Communication

Nurse_Opening_Style, Doctor_Opening_Style, Dialogue_Word_Count, Issue_Word_Count

Compliance & Target

Patient_Informed_Flag, Structured_Handover_Flag, Target_Is_Negative (1 = Negative, 0 = Neutral)

📁 Repository Structure

📦 hospital-patient-experience-ai-dashboard
 ┣ 📜 README.md                                     # Project documentation & key findings
 ┣ 📄 few_shot_lab.docx                             # Few-shot prompt engineering lab & evaluation
 ┣ 📊 Hospital_Patient_Experience_Dashboard.xlsx    # 4-tab executive Excel dashboard & analysis
 ┗ 📈 Hospital_100_Patients_ML_Dataset.csv           # Source dataset (100 patient interaction records)


🛠️ Skills & Tools Demonstrated

AI & Prompt Engineering: Few-Shot Learning, Role-Based Prompting, Sentiment & Root-Cause Classification

Healthcare Analytics: SLA Tracking, Clinical Handover Evaluation, Patient Experience (PX) Benchmarking

Excel & BI Modeling: Dynamic KPI Cards, Multi-Series Charting, Data Dictionary Design, Automated Insights
