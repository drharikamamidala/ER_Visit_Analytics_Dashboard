# 🏥 Hospital Emergency Room (ER) Visit Analytics Dashboard

## 📌 Project Description

Developed an **interactive Power BI dashboard** analyzing **9,216 Emergency Room patient visits** across 2019-2020 to uncover patterns in patient flow, satisfaction metrics, wait times, and departmental referrals, enabling data-driven operational improvements and enhanced patient care delivery.

![ER Visit Dashboard](./screenshots/dashboard.jpeg)

---

## 📊 Dataset Details

- **Source:** Hospital Emergency Room Visit Records
- **Records:** 9,216 patient visits
- **Time Period:** 2019-2020
- **Key Attributes:**
  - Visit Date & Time
  - Patient Demographics (Age, Gender, Race)
  - Patient Satisfaction Score (0-10 scale)
  - Wait Time (minutes)
  - Administrative Appointment Flag
  - Department Referral
  - Patient Identifier

---

## 🔍 Key Findings (Data-Driven Impact)

1. **Administrative vs. Non-Administrative Visit Balance**

   - **50.04%** of visits were administrative appointments, while **49.96%** were non-administrative (walk-ins/emergencies)
   - Understanding this split enables better resource allocation and staffing optimization
   - **Dashboard Visual:** Total Patient Visits card showing administrative/non-administrative split

2. **Patient Satisfaction Analysis**

   - Average satisfaction score of **5.47/10** indicates significant room for improvement
   - **75.1%** of patients were referred from other departments, suggesting strong interdepartmental collaboration
   - Satisfaction varies notably across age groups, with darker green indicating higher satisfaction rates
   - **Dashboard Visual:** Patient satisfaction metrics and age-group satisfaction heatmap

3. **Wait Time Performance**

   - Average wait time of **35.26 minutes** provides a baseline for operational efficiency targets
   - Wait times vary significantly by department referral type and patient demographics
   - **Dashboard Visual:** Average Wait Time indicator with trend analysis

4. **Seasonal & Weekly Patterns**

   - **Weekday visits (6.6K)** significantly outnumber **Weekend visits (2.6K)**, highlighting staffing needs
   - Patient volume increased from **4,338 visits in 2019** to **4,878 visits in 2020** (12.5% growth)
   - Peak visit month identified to optimize resource planning
   - **Dashboard Visual:** Patients by WeekType, Total Patients Visits by Year trend

5. **Age Group Distribution**

   - **Adult patients (7,106)** represent the largest age group, followed by Middle Childhood (719) and Teenagers (697)
   - Targeted care protocols can be developed for each demographic segment
   - **Dashboard Visual:** Total Patients by Age Group horizontal bar chart

6. **Department Referral Insights**

   - **58.59%** of patients were walk-ins with **no prior referral (5,400 patients)**
   - General Practice leads referrals with **1,840 patients**, followed by Orthopedics (995) and Physiotherapy (276)
   - Cardiology, Neurology, Gastroenterology, and Renal departments show lower referral volumes
   - **Dashboard Visual:** Total Patients by department_referral breakdown

7. **Gender Distribution**
   - **Female patients (51.1%)** slightly outnumber **Male patients (48.7%)**, with 75.1% categorized as "Unknown" gender
   - Gender-specific care protocols may be warranted based on utilization patterns
   - **Dashboard Visual:** Gender Breakdown circular indicators

---

## 📈 Dashboard Components

### Executive Overview Section

- **Total Patient Visits Card:** Displays 9,216 total visits with administrative/non-administrative split
- **Average Satisfaction Score:** 5.47/10 with trend visualization
- **% Referred Patients:** 75.1% referral rate indicator
- **Average Wait Time:** 35.26 minutes with performance tracking
- **AM/PM Split:** 41.41% AM visits vs. 58.59% PM visits, showing peak utilization periods

### Patient Demographics Analysis

- **Patients by WeekType:** Bar chart comparing weekday (6.6K) vs. weekend (2.6K) volumes
- **Total Patients by Age Group:** Horizontal bar showing distribution across Infancy, Early Childhood, Middle Childhood, Teenager, and Adult categories
- **Gender Breakdown:** Visual representation of Male (48.7%), Female (51.1%), and Unknown (75.1%) proportions

### Time Series & Trends

- **Total Patients Visits (Monthly):** Line chart showing monthly fluctuations with peak at 1,024 visits in September
- **Total Patients Visits by Year:** Growth trend from 2019 (4,338) to 2020 (4,878)

### Department & Satisfaction Metrics

- **Total Patients by department_referral:** Breakdown showing None (5,400), General Practice (1,840), Orthopedics (995), Physiotherapy (276), Cardiology (248), Neurology (193), Gastroenterology (178), and Renal (86)
- **Satisfaction Heatmap by Age & Race:** Matrix visualization showing satisfaction levels across different patient demographics, with darker green indicating higher satisfaction

---

## 🎨 Dashboard Design Features

- **Color Scheme:** Professional teal/green palette with clear visual hierarchy
- **Interactive Filters:** AM/PM toggle, Average Wait Time selector
- **KPI Cards:** Large, easy-to-read metrics for key performance indicators
- **Trend Lines:** Smooth line visualizations for temporal patterns
- **Heatmap:** Intuitive color-coding for satisfaction analysis across demographics

---

## 💡 Business Impact & Recommendations

### Operational Efficiency

- **Staffing Optimization:** Increase weekday staffing by 254% over weekend levels based on volume patterns
- **Peak Hour Management:** Allocate additional resources during PM hours (58.59% of visits)
- **Capacity Planning:** Prepare for continued growth trajectory (12.5% YoY increase)

### Patient Experience Enhancement

- **Wait Time Reduction:** Focus on reducing the 35.26-minute average through process improvements
- **Satisfaction Improvement:** Target initiatives to improve the 5.47/10 satisfaction score
- **Age-Specific Care:** Develop specialized protocols for Adult patients (77% of volume)

### Department Coordination

- **Referral Pathway Optimization:** Strengthen coordination with General Practice (largest referral source)
- **Specialty Support:** Enhance Orthopedics, Physiotherapy, and Cardiology referral workflows
- **Walk-In Efficiency:** Optimize triage and care delivery for 58.59% walk-in patients

### Strategic Insights

- **Resource Allocation:** Align staffing and equipment with observed weekday/weekend patterns
- **Quality Initiatives:** Address satisfaction disparities across age groups and demographics
- **Growth Planning:** Infrastructure and staffing plans should account for sustained 12%+ annual growth

---

## 🛠️ Technical Implementation

### Data Modeling

- **Fact Table:** hospital_er (patient visit records)
- **Key Measures:**
  - Total Patient Visits
  - Average Satisfaction Score
  - Average Wait Time
  - % Referred Patients
  - Administrative vs. Non-Administrative Split

### DAX Calculations (Key Measures)

#### Total Patient Visits

```dax
Total Patient Visits = COUNTROWS(hospital_er)
```

Counts the total number of emergency room patient visits.

#### Average Satisfaction Score

```dax
Average Satisfaction = AVERAGE(hospital_er[patient_sat_score])
```

Computes the mean patient satisfaction score across all visits.

#### % Referred Patients

```dax
% Referred Patients = 
DIVIDE(
    CALCULATE(COUNTROWS(hospital_er), hospital_er[department_referral] <> "None"),
    [Total Patient Visits]
)
```

Calculates the percentage of patients who were referred from other departments.

#### Average Wait Time

```dax
Average Wait Time = AVERAGE(hospital_er[patient_waittime])
```

Computes the average wait time in minutes across all patient visits.

#### Administrative Visit %

```dax
Administrative % = 
DIVIDE(
    CALCULATE(COUNTROWS(hospital_er), hospital_er[patient_admin_flag] = TRUE),
    [Total Patient Visits]
)
```

Calculates the percentage of visits that were administrative appointments.

#### AM/PM Visit Distribution

```dax
AM Visits = 
CALCULATE(
    [Total Patient Visits],
    HOUR(hospital_er[date]) < 12
)

PM Visits = 
CALCULATE(
    [Total Patient Visits],
    HOUR(hospital_er[date]) >= 12
)

% AM Visits = DIVIDE([AM Visits], [Total Patient Visits])
% PM Visits = DIVIDE([PM Visits], [Total Patient Visits])
```

Segments patient visits by morning (AM) and afternoon/evening (PM) periods.

#### Weekday vs. Weekend Classification

```dax
WeekType = 
IF(
    WEEKDAY(hospital_er[date]) IN {1, 7},
    "Weekend",
    "Weekday"
)
```

Categorizes visits as weekday or weekend to identify utilization patterns.

---

## 📊 Data Dictionary

| Column Name           | Data Type | Description                                          |
| --------------------- | --------- | ---------------------------------------------------- |
| date                  | DateTime  | Date and time of patient visit                       |
| patient_id            | String    | Unique patient identifier                            |
| patient_gender        | String    | Patient gender (M/F/Unknown)                         |
| patient_age           | Integer   | Patient age in years                                 |
| patient_sat_score     | Integer   | Patient satisfaction score (0-10)                    |
| patient_first_inital  | String    | Patient first name initial                           |
| patient_last_name     | String    | Patient last name                                    |
| patient_race          | String    | Patient race/ethnicity                               |
| patient_admin_flag    | Boolean   | True if administrative appointment, False otherwise  |
| patient_waittime      | Integer   | Wait time in minutes before being seen               |
| department_referral   | String    | Department that referred the patient (or "None")     |

---
