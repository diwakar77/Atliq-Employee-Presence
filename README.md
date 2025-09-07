
# Employee-Presence-Dashboard

### Dashboard Link : https://app.powerbi.com/groups/me/reports/faf674b0-7f8b-4870-83c8-3f056b432773/f9cbf740b49a16da224c?ctid=ff355289-721e-4dd7-a663-afec62ab9d54&experience=power-bi

## Problem Statement
Monitoring employee presence, work-from-home (WFH), and sick leave trends is critical for HR and management teams to ensure productivity, employee well-being, and operational efficiency. Manual tracking from Excel sheets is inefficient, error-prone, and time-consuming.

This dashboard provides an automated, interactive solution to analyze employee presence across different dates, months, and working patterns. It enables HR leaders to track employee attendance, identify absenteeism trends, and monitor WFH and sick leave utilization — allowing data-driven workforce planning and decision-making.

### Steps Followed
- Step 1 : Imported raw attendance data (Excel/CSV) into Power BI Desktop.

- Step 2 : Used Power Query Editor for data cleaning and transformation: 
   
    Unpivoted date columns into rows.
   
    Standardized values (P, WFH, SL, WO, ML, etc.) for consistency.
   
    Created a structured fact table (Final Data) with employee-level daily records.

- Step 3 : Built a Date Table for time intelligence (Day, Month, Week).

- Step 4 : Created calculated measures in DAX for KPIs:
    
    Employee Presence % = DIVIDE([Present Days], [Total Working Days],0)

    WFH % = DIVIDE([WFH Count],[Present Days],0)

    SL % = DIVIDE([SL Count],[Total Working Days],0)

    Total Working Days:
          
          Total Working Days = 
          var totaldays = COUNT('Final Data'[Value])
          var nonworkingdays = CALCULATE(COUNT('Final Data'[Value]),'Final Data'[Value] in {"WO", "HO"}) 
          RETURN
          totaldays - nonworkingdays
    Present Days:
          
          Present Days = 
          VAR PRESENTDAY=CALCULATE(COUNT('Final Data'[Value]),'Final Data'[Value] IN {"P"})
          RETURN
          PRESENTDAY+ [WFH Count]

    WFH Count:
       
          WFH Count = SUM('Final Data'[WorkFromHome Count])
    
    Sick Leave Count:
        
          SL Count = SUM('Final Data'[SickLeave Count])
          
- Step 5 : Designed a Summary Dashboard Page:

    KPI cards showing Presence %, WFH %, SL %, Total Present Days, WFH Count, Sick Leave Count.

    Trend charts for Presence %, WFH %, SL % over time.

    Donut charts showing distribution of WFH and Sick Leaves.

    Day-of-week analysis table for Presence %, WFH %, and SL %.

- Step 6 : Created Drill-through functionality:

    From employee summary table → drill through to detailed daily attendance records.

    “Employee Detail Page” shows presence/leave type for each date.

- Step 7 : Applied filters:

    By date, by month, and excluded weekends (WO).

- Step 8 : Designed the report with corporate theme (red-white) and branding.

- Step 9 : Published to Power BI Service for sharing with HR & Management stakeholders.

## Snapshot of Dashboard

### Summary Page

![Summary](https://image2url.com/images/1757269309387-2a48ea01-3a3f-4dd6-822a-357bcabdc1bc.png)

### Employee Detail Page

![Employee](https://image2url.com/images/1757269433173-51aec417-7531-46d5-aebc-52182f87050c.png)

## Insights

### From the dashboard, the following insights were derived:

#### Overall KPIs:

    Employee Presence: 91.82%

    Work From Home: 9.44%

    Sick Leave: 1.18%

    Day of Week Analysis:

    Highest presence observed on Tuesday (95.5%).

    Lowest presence observed on Friday (89.1%).

#### Work From Home Trends:

    WFH peaked mid-month, gradually increasing toward end of month.

    Sick Leave Patterns:

    SL % spiked around specific dates, indicating possible seasonal/clustered absenteeism.

#### Employee-level Drill Through:

    Managers can drill into individual employee attendance patterns for performance evaluation.

### Business Impact

    Reduced manual attendance tracking efforts by 70%.

    Enabled HR to identify absenteeism patterns and plan resources effectively.

    Improved transparency of WFH and sick leave usage.

    Created a scalable model that can be applied monthly with new attendance data.
