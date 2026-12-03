# virtualworks-task3-web-traffic-analytics

Task 3: Web Traffic Analytics

Overview

This deliverable covers Task 3 (ID: task3) — Web Traffic Analytics for the VirtualWorks Data Analytics Internship. It examines website traffic logs to evaluate page views, session duration, bounce/drop-off points, and user journey progression across pages and device categories, and pairs those patterns with practical engagement improvements.

Visual Summary

Methodology & Analytics Concepts

Traffic & Journey Structure: Tracks sessions from entry (Landing_Page) through engagement (Page_Views, Session_Duration_Sec, Engaged_Session) to exit (Exit_Page), aligned with standard web analytics and Google Analytics 4 journey concepts (http://www.youtube.com/watch?v=-Y-RQtYLpHM).

Drop-Off & Bounce Signals: Identifies single-page exits (Bounce_Flag = 1), low-duration exits on Home and Blog, and progression toward Pricing and Checkout (Journey_Stage and Drop_Off_Status).

Data Hygiene & Reliability: Keeps raw session records intact in Traffic_Logs, separates live formulas from inputs, and notes practical data-quality safeguards such as excluding internal/test traffic and checking funnel drop-offs across devices.

Files Included

Web_Traffic_Analytics_Task3.xlsx — Multi-sheet Excel workbook containing:

Traffic_Logs: Session-level dataset with formula-driven Journey_Stage and Drop_Off_Status columns plus summary totals/averages.

Journey_Analysis: Dynamic KPIs (COUNTA, SUM, AVERAGE, COUNTIF, SUMIF, AVERAGEIF), exit-page and device breakdown tables, and a column chart.

Insights_Recommendations: Actionable observations and engagement improvements.

task3_web_traffic_summary.png — Visual chart summarizing dwell time by exit page and bounce rates by device category.

README_Task3.md — Documentation for the Task 3 submission.

Key Takeaways & Recommended Improvements

Mobile Bounce & Dwell Gap: Mobile sessions in the sample dataset experience higher bounce and drop-off rates than desktop sessions—prioritize mobile speed, layout clarity, and clear next-step links.

High-Intent Progression (Pricing & Checkout): Sessions reaching Pricing and Checkout log longer durations and more page views—streamline product-to-pricing transitions and reduce checkout friction.

Ongoing Measurement: Verify event/page tracking, filter out internal traffic, and compare funnel completion across devices before rolling out UI changes.
