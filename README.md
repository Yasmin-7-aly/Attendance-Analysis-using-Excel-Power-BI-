# Attendance Analysis Project  

## 📌 Overview  
This project analyzes employees’ attendance data using **Excel (Power Query)** and **Power BI**.  
It is built to transform raw attendance data (exported from the fingerprint device) into structured reports:  

1. **Raw Data** → Original attendance data (from device).  
2. **Daily Summary** → Daily in/out times, late arrivals, early leaving, and overtime.  
3. **Monthly Summary** → Aggregated metrics per employee (total late hours, early leaving, overtime).  

Finally, a **Power BI Report** is created to visualize KPIs and insights for management.  

---

## 📂 Files in the Repository  
- **Attendance_data.csv** → The dataset file (replace data here with new exports).  
- **Attendance_Report.xlsx** → Excel file containing:  
  - Raw  
  - DailySummary  
  - MonthlySummary  
  - Automated transformations with Power Query  
- **Attendance_Dashboard.pbix** → Power BI dashboard with KPIs and visuals.  

---

## ⚙️ How It Works  
1. The attendance device exports data into a CSV file (**Attendance_data.csv**).  
2. Excel (Power Query) transforms the raw data into:  
   - **DailySummary** (clean daily data).  
   - **MonthlySummary** (aggregated monthly data).  
3. Power BI connects to these summaries and generates:  
   - **KPIs** (cards like total employees, avg. in/out time, total late, etc.).  
   - **Charts & visuals** (attendance patterns, overtime distribution, etc.).  

---

## 🔄 How to Refresh with New Data  
1. Open the file **Attendance_data.csv**.  
2. Delete the old records and paste/enter the new exported data (⚠️ keep the same column headers).  
3. Save the file.  
4. Open **Attendance_Report.xlsx** → go to **Data → Refresh All**.  
   - The **Raw, DailySummary, MonthlySummary** will update automatically.  
5. Open **Attendance_Dashboard.pbix** → click **Refresh** to update the visuals.  

---

## 📊 KPIs in Power BI  
- **Total Employees**. 
- **Average In Time**.  
- **Average Out Time**.  
- **Total Working Hours**.  
- **Total Late Hours**.  
- **Total Early Leaving**.  
- **Total Overtime**.  

---

## 🚀 Usage  
This solution makes it very easy for the end-user:  
- Just **replace the dataset** (Attendance_data.csv).  
- Hit **Refresh** in Excel/Power BI.  
- Get updated daily & monthly summaries with dashboards automatically.  

---

## 📸 Screenshots  


### Power BI Dashboard  
![Power BI Dashboard](https://github.com/Yasmin-7-aly/Attendance-Analysis-using-Excel-Power-BI-/blob/main/Attendance%20Report.png)

---

## 🛠️ Tools Used  
- Microsoft Excel (Power Query).  
- Microsoft Power BI.  
