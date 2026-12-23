# Rent Management & Payment Reminder Automation (n8n)
Google Sheets se kiraye ka record le kar Gmail se email bhejne wala workflow.

![Workflow](workflow-png.png)

## Workflow
1. **Schedule Trigger**: tay waqt par workflow chalata hai
2. **Google Sheets**: rent ka data parhta hai
3. **If**: condition check karta hai
4. **Gmail**: result ke mutabiq email bhejta hai

## Setup
1. JSON file n8n mein import karein
2. Google Sheets aur Gmail credentials connect karein
3. Apni Sheet select karke workflow publish karein
