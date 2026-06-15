## 📌 Project Overview

This project automates equipment inventory management using SharePoint Lists and Power Automate. The solution tracks equipment assignments and returns, updates stock quantities automatically, and sends low-stock notifications to administrators.

---

## 🚨 Business Problem

Managing equipment inventory manually can lead to inaccurate stock counts, missed notifications, and difficulty tracking assigned assets. Administrators often rely on spreadsheets, emails, or manual updates to monitor inventory.

---

## 🏗️ Solution Architecture

- SharePoint List: IT Inventory
- SharePoint List: IT Asset Assignment
- Power Automate: Asset Assignment Flow
- Power Automate: Asset Return Flow
- Microsoft Entra ID: Employee Lookup
- Outlook: Low Stock Email Notifications

---

## ⚙️ Workflow Process

### Asset Assignment

1. User creates an item in **IT Asset Assignment**
2. Inventory quantities are updated automatically
3. Available Quantity decreases
4. Assigned Quantity increases
5. Inventory status is updated
6. Low-stock email notification is sent when threshold is reached

### Asset Return

1. Return Status is changed to **Returned** or **Cancelled**
2. Inventory quantities are restored automatically
3. Available Quantity increases
4. Assigned Quantity decreases
5. Inventory status is updated

---

## ✨ Key Features

- Automated inventory tracking
- Asset assignment automation
- Asset return automation
- Low-stock email notifications
- Automatic inventory status updates
- Microsoft Entra ID integration
- Real-time stock visibility

---

## 🛠️ Skills Demonstrated

- SharePoint List Design
- Power Automate Development
- Workflow Automation
- Conditional Logic
- Dynamic Expressions
- Inventory Management
- Microsoft 365 Administration
- Business Process Automation

---

## 🚀 Future Enhancements

- Power Apps interface for inventory requests
- Equipment reservation system
- Asset approval workflow
- Dashboard reporting with Power BI
- QR code asset tracking
- Equipment audit and history reporting

---
