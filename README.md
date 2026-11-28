# Ganpati Realtors 2026: Sales Performance & Brokerage Leakage RCA

## 🎥 Video Presentation Walkthrough
👉 **[Watch Full SQL & Business Presentation Video](https://drive.google.com/file/d/1jjm-l-cZx9yiTkHbsUjzP52aKdXdoqdF/view?usp=sharing)**

---

## 📌 Project Overview
An end-to-end SQL analytical case study examining **1,350 real estate inquiries** across Kolkata micro-markets in 2026. The analysis establishes a baseline for **1,000 closed deals** and conducts a Root Cause Analysis (RCA) on **350 non-closed inquiries** (cancelled and on-hold) to identify revenue leakage and build a 2027 recovery roadmap.

## 🗄️ Database Schema
Normalized relational database built in **MySQL Workbench** consisting of 4 tables and an analytical view:
- `Projects`: Developer details, corridor zones, and construction status (Ready-to-Move vs. Under-Construction).
- `Clients`: Buyer demographics, age brackets, and home-loan status.
- `Sales_2026`: 1,000 closed transactions.
- `Deals_Pipeline_2026`: 350 cancelled and on-hold pipeline inquiries.

## 📊 Key Findings
- **Phase 1 (Closed Sales Baseline):** 1,000 closed deals generated **₹24.68 Cr** in net realized brokerage, peaking in October (108 closed deals).
- **Phase 2 (Brokerage Leakage):** 350 non-closed leads resulted in **₹7.94 Cr** in leaked/at-risk brokerage (**₹4.81 Cr** lost across 211 cancelled leads; **₹3.13 Cr** stuck in 139 on-hold deals).
- **Root Cause Drivers:**
  1. **Financing Friction:** Home loan rejections and pending bank sanctions blocked over **₹3.07 Cr** in brokerage.
  2. **Channel Risk:** Online portals (99acres & MagicBricks) accounted for **74%** of pipeline drop-offs (**₹4.32 Cr** combined leakage).
  3. **Project Delays:** Under-construction projects drove disproportionate losses, led by *The Varanda* in North Kolkata (**₹48.60 Lakhs** leaked).

## 🚀 2027 Strategic Recommendations
1. **Recover ₹3.13 Cr On-Hold Pool:** Fast-track PSU bank sanctions and enforce mandatory drop-reason logging.
2. **Pre-Screen Portal Leads:** Verify home-loan eligibility early for 99acres and MagicBricks buyers.
3. **Scale High-Converting Stock:** Double down on Corporate Tie-Ups, Central South luxury, and ready-to-move metro-connected units.

## 🛠️ Tools & SQL Concepts Used
- **Tools:** MySQL Workbench, Microsoft Excel, PowerPoint, VN Video Editor
- **SQL Techniques:** Joins, CTEs, Window Functions (`DENSE_RANK`, Ratios), `UNION ALL`, `CASE`, `COALESCE`, Subqueries, and Views.
