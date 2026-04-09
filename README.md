# Hotel Tax & Compliance Calculator – KK Collection

![Industry](https://img.shields.io/badge/Industry-Hospitality%20%26%20Tourism-orange)
![Region](https://img.shields.io/badge/Region-Sri%20Lanka-brightgreen)
![Logic](https://img.shields.io/badge/Logic-VAT%20%7C%20SSCL%20%7C%20Service%20Charge-blue)

A custom-built financial automation tool designed for **KK Collection** to simplify complex tax calculations for front-office and accounting teams. This application solves the operational challenge of manual VAT deductions for diplomatic guests and ensured 100% billing accuracy.

---

## 🛑 The Problem
In the Sri Lankan hospitality sector, reservation systems often display only tax-inclusive (Gross) rates. When diplomatic guests (who are exempt from the 18% VAT) stay at the hotel, the front-office team previously had to manually back-calculate the VAT portion. 

**Challenges included:**
* High risk of manual calculation errors.
* Delays during guest check-out.
* Inconsistent billing for diplomatic invoices.
* Complexities in separating Service Charge (10%) from SSCL and VAT.

---

## ✅ The Solution
I developed a dual-module web application that automates the entire tax breakdown process based on current Sri Lankan inland revenue regulations.

### **1. Add Tax (Net to Gross)**
Calculates the final billable amount from a base rate by adding:
* Service Charge (10%)
* SSCL (Social Security Contribution Levy)
* VAT (18%)

### **2. Remove Tax (Gross to Net)**
The "Reverse Calculator" used for diplomatic billing. It instantly extracts:
* **VAT Portion:** (To be deducted for exempt guests)
* **SSCL & Service Charge:** (Remaining components)
* **Net Revenue:** The base price.

---

## 🚀 Impact & Results
* **Accuracy:** Eliminated human error in VAT and SSCL reporting.
* **Efficiency:** Check-out time for diplomatic guests was reduced from minutes to seconds.
* **Compliance:** Ensures all invoices follow the exact statutory tax sequencing.
* **User Friendly:** Simple Bootstrap-based UI designed for fast-paced front-office environments.

---

## 🛠 Tech Stack
* **Language:** PHP (Backend Logic)
* **Frontend:** HTML5, CSS3, Bootstrap 5 (Responsive)
* **Logic:** Custom financial algorithms for SL Tax Compliance.

---

## 📸 Functional Showcase
> *The interface is designed for speed and precision.*

| Home Page | Net to Gross Module | Gross to Net (Reverse) Module |
|---|---|---|
| ![Home Page](images/front.jpg) | ![Add Tax](images/add-tax.jpg) | ![Remove Tax](images/remove-tax.jpg) |

---

## 🔒 Confidentiality & IP
This is a proprietary tool developed as part of a technical solution for **KK Collection** via **Tecpins Web Solutions**. The source code is private to maintain business logic security.

---

### 👨‍💻 Developed By
**Prasad Chinthaka** *Professional Accountant & Full-Stack Developer* [Tecpins Web Solutions](https://tecpinswebsolutions.lk/)
