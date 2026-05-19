# HR Employee Attrition Dashboard

**Developed by:** Pradeep Moorthy  
**Date:** April 2025  
**Tool:** Microsoft Power BI  
**Dataset:** HR Employee Attrition Data  
**GitHub:** [HR-attrition-dashboard](https://github.com/PradeepMoorthy035790/HR-attrition-dashboard)

---

## 📋 Project Overview

An interactive Power BI dashboard analyzing employee attrition patterns in an organization. This dashboard provides HR teams with actionable insights into why employees leave, identifying key risk factors and demographic trends.

**Purpose:** Enable data-driven HR decisions to reduce employee turnover and improve retention strategies.

---

## 📊 Dashboard Features

### Key Metrics Visualized
- **Total Employees:** Organization-wide headcount
- **Attrition Rate:** Overall and department-specific churn rates
- **Attrition Count:** Absolute number of employees who left
- **Average Tenure:** Average years of service
- **Voluntary vs. Involuntary:** Separation type breakdown

### Dimensions Analyzed
1. **Demographic Factors**
   - Age groups and age ranges
   - Gender distribution
   - Marital status
   - Education level

2. **Employment Factors**
   - Department
   - Job role
   - Job level (seniority)
   - Tenure/Years at company
   - Years since last promotion

3. **Compensation & Benefits**
   - Salary bands
   - Monthly income
   - Stock option levels
   - Performance ratings

4. **Work Environment**
   - Job satisfaction
   - Work-life balance
   - Environment satisfaction
   - Relationship satisfaction
   - Job involvement

---

## 🎯 Key Insights Discovered

### High-Risk Groups (Likely to Leave)
- **Early Career Employees:** High attrition in first 0-5 years (onboarding/fit issues)
- **Single Employees:** Higher attrition than married employees
- **Lower Job Levels:** Entry-level positions show higher turnover
- **Lower Salaries:** Compensation is a key driver of attrition
- **Dissatisfied Employees:** Low job satisfaction strongly correlates with leaving

### Retention Opportunities
- **Promote Frequently:** Employees with recent promotions have lower attrition
- **Improve Work Environment:** Environment satisfaction directly impacts retention
- **Competitive Compensation:** Higher salary bands show lower turnover
- **Job Involvement:** More engaged employees stay longer

---

## 📁 Project Structure

```
HR-attrition-dashboard/
├── project.pbix                              # Power BI Dashboard File
├── WA_Fn-UseC_-HR-Employee-Attrition.csv    # Source Dataset
├── README.md                                 # This file
└── .gitignore                               # Git ignore rules
```

---

## 📈 Dashboard Sections

### 1. Overview Page
- **Total headcount** and **attrition metrics**
- **Trend analysis** - Attrition over time
- **Department breakdown** - Which departments have highest turnover
- **Key performance indicators** - Critical retention metrics

### 2. Demographic Analysis
- **Age-based attrition** - Visual breakdown by age groups
- **Gender distribution** - Comparing attrition by gender
- **Marital status** - Impact of personal relationships on retention
- **Education level** - Does education affect attrition?

### 3. Employment Analysis
- **By department** - Sales, HR, R&D, Technical Degree
- **By job role** - Software Engineer, Sales Executive, Manager, etc.
- **By job level** - Entry, Mid, Senior, Executive
- **Tenure patterns** - When employees are most likely to leave

### 4. Compensation & Satisfaction
- **Salary band analysis** - Income groups and attrition
- **Satisfaction metrics** - Job, environment, relationship satisfaction
- **Work-life balance** - Impact on retention
- **Performance ratings** - High performers vs. attrition

---

## 💡 Insights & Recommendations

### Problem Statement
High employee attrition increases recruiting costs, knowledge loss, and team instability. Data-driven insights help prioritize retention efforts.

### Key Findings

1. **Entry-Level Crisis**
   - 0-5 years: Highest attrition (likely due to fit, onboarding, or external opportunities)
   - **Action:** Improve onboarding, mentorship, early career development

2. **Compensation Matters**
   - Lower salary bands (0-50K) have significantly higher attrition
   - **Action:** Conduct compensation review, especially for entry-level roles

3. **Satisfaction is Critical**
   - Low job satisfaction = 40%+ attrition rate
   - Low environment satisfaction correlates with leaving
   - **Action:** Pulse surveys, workplace improvements, role alignment

4. **Single Employees at Risk**
   - Higher attrition than married employees
   - May indicate life changes (relocation, new opportunities)
   - **Action:** More flexibility in work arrangements

5. **Promotion Impact**
   - Recent promotions = lower attrition
   - Long tenure without promotion = higher attrition
   - **Action:** Regular career development conversations, clear growth paths

---

## 🔧 Technical Details

### Data Source
- **File:** WA_Fn-UseC_-HR-Employee-Attrition.csv
- **Records:** 1,470 employee records
- **Columns:** 35 attributes (demographics, employment, satisfaction, performance)
- **Time Period:** Historical snapshot of HR data

### Power BI Features Used
- **Filters & Slicers** - Interactive filtering by department, role, age, etc.
- **DAX Calculations** - Custom measures for attrition rates, percentages
- **Visualizations** - Bar charts, pie charts, cards, tables, matrix visuals
- **Drill-through Pages** - Deep-dive analysis capabilities
- **Conditional Formatting** - Color-coded risk levels and trends

### Key Measures Calculated
```
Attrition Rate = (Count of Attrition = Yes) / Total Count of Employees
Attrition Count = CALCULATE(COUNT(Employees), Employees[Attrition] = "Yes")
Average Tenure = AVERAGE(Employees[YearsAtCompany])
```

---

## 💼 Business Applications

### For HR Teams
- Identify flight risks before they leave
- Understand key drivers of attrition
- Benchmark department performance
- Track impact of retention initiatives

### For Leadership
- Understand organizational health
- Allocate resources to high-turnover areas
- Set retention goals and track progress
- Inform talent management strategy

### For Managers
- Identify at-risk team members
- Understand root causes in their departments
- Prioritize engagement and development activities
- Measure effectiveness of retention efforts

---

## 📊 How to Use the Dashboard

### Opening the File
1. Download the `project.pbix` file
2. Open in **Microsoft Power BI Desktop** (free download)
3. Refresh data connection if needed
4. Explore interactive visualizations

### Interacting with Dashboard
- **Click filters** to segment data by department, role, age, etc.
- **Hover over charts** to see detailed values
- **Drill-through** to see individual employee records
- **Export insights** to Excel or PowerPoint for presentations

### Customization
- Modify measures for your specific metrics
- Add filters for your organizational structure
- Adjust date ranges for trend analysis
- Connect to live HR system for real-time updates

---

## 📈 Recommended Analysis Workflow

1. **Start with Overview** → Understand overall attrition picture
2. **Filter by Department** → Identify high-risk areas
3. **Analyze Demographics** → Understand who is leaving
4. **Review Satisfaction** → Understand why they're leaving
5. **Identify Patterns** → Spot correlations and trends
6. **Action Planning** → Develop targeted retention strategies

---

## 🔄 Future Enhancements

### Possible Extensions
- **Predictive Modeling** - ML model to predict who might leave
- **Cohort Analysis** - Track retention by hire date cohort
- **Exit Interview Integration** - Combine with actual exit reasons
- **Cost Impact** - Calculate cost of attrition (recruitment, training, loss of productivity)
- **Benchmarking** - Compare against industry standards
- **What-if Analysis** - Model impact of retention initiatives

### Data to Add
- Exit interview notes/reasons
- Department transfer history
- Promotion history timeline
- Performance improvement plans
- Training and development participation
- Engagement survey scores
- Salary history

---

## 📚 Dataset Description

### Dataset: HR Employee Attrition

**Attributes (35 total):**

**Demographic:**
- Age, Gender, Marital Status, Department

**Employment:**
- Job Role, Job Level, Years At Company, Years Since Last Promotion
- Years In Current Role, Total Working Years

**Compensation:**
- Monthly Income, Monthly Rate, Daily Rate, Hourly Rate
- Stock Option Level, Percent Salary Hike

**Satisfaction:**
- Job Satisfaction (1-4 scale)
- Environment Satisfaction (1-4 scale)
- Relationship Satisfaction (1-4 scale)
- Job Involvement (1-4 scale)

**Work-Life Balance:**
- Work-Life Balance (1-4 scale)
- Distance From Home

**Performance:**
- Performance Rating (3-4 scale)
- Training Times Last Year
- Over18

**Target Variable:**
- Attrition (Yes/No)

---

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ Data visualization best practices
- ✅ Dashboard design for business intelligence
- ✅ HR analytics and insights generation
- ✅ Interactive reporting with Power BI
- ✅ Actionable insights from data

---

## 📧 Contact & Questions

**Author:** Pradeep Moorthy  
**Email:** pradeep035790@gmail.com  
**LinkedIn:** [Pradeep Moorthy](https://www.linkedin.com/in/pradeepsmoorthy/)

---

## 📄 License

This project is open source and available under the MIT License.

---

**Last Updated:** May 2026  
**Status:** ✅ Complete & Production-Ready
