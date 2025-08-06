# 📋 Just Click – Version Update Test Plan

This document outlines the **Test Plan** for the upcoming version update of **Just Click**, an AI-powered manual testing tool that converts blueprint PDFs into automated Selenium tests with human-like logic.

---

## 🧾 Objective

To validate the new features and enhancements introduced in the latest version of **Just Click** while ensuring existing functionalities remain stable.

---

## 🔍 Scope

### ✅ In Scope

* PDF upload & parsing functionality
* Dynamic test case generation (LLM prompt flow)
* Selenium execution engine
* Error handling & fail screenshot capture
* Word report generation
* Flask UI improvements

### ❌ Out of Scope

* API testing module (planned for future version)
* Multi-language support (future release)

---

## 🛠️ Test Strategy

* **Testing Types**: Functional, Regression, UI Testing
* **Approach**: Combination of manual testing and Selenium-based automated testing
* **Test Cycles**: 2 major cycles + 1 regression sweep

---

## 🧪 Test Environment

| Component      | Details                              |
| -------------- | ------------------------------------ |
| OS             | Windows 11 / Ubuntu (Docker)         |
| Browser        | Chrome 122+                          |
| Python Version | 3.10+                                |
| Tools          | Flask, Selenium, OpenAI, Python-docx |

---

## 📑 Test Deliverables

* ✅ Test Case Document (.xlsx / GitHub issue board)
* ✅ Defect Logs
* ✅ Execution Report (Auto-generated Word Report)
* ✅ Summary Report (Manual - Power BI if required)

---

## 🔐 Entry Criteria

* Code freeze for version update
* Dev handoff with feature list and Git commits
* Local build and test server available

## 🔓 Exit Criteria

* 95%+ test cases passed
* No Critical / High priority defects open
* Word report + Power BI summary generated and reviewed

---

## 🧠 Risks & Mitigation

| Risk                                     | Mitigation Plan                        |
| ---------------------------------------- | -------------------------------------- |
| LLM API rate limit                       | Implement fallback retry with delay    |
| PDF parsing fails on edge cases          | Introduce validation + pre-check layer |
| Flask server crash on concurrent uploads | Add threading & error logger           |

---

## 📋 Test Case Overview

| Test ID | Test Description                            | Type       | Priority |
| ------- | ------------------------------------------- | ---------- | -------- |
| TC001   | Verify PDF upload and filename display      | Functional | High     |
| TC002   | Validate prompt-based test generation       | Functional | High     |
| TC003   | Ensure Selenium runs correct test flow      | Functional | High     |
| TC004   | Report generated in Word after test         | Functional | Medium   |
| TC005   | UI buttons respond correctly on all screens | UI         | Medium   |
| TC006   | Error shown if invalid PDF is uploaded      | Negative   | High     |
| TC007   | Screenshot captured on test failure         | Functional | High     |
| TC008   | Dynamic logs displayed in Flask interface   | UI         | Low      |

---

## 👥 Roles & Responsibilities

| Role        | Responsibility                      |
| ----------- | ----------------------------------- |
| QA Engineer | Write test cases, execute, log bugs |
| Developer   | Fix issues, assist with debugging   |
| PM/Product  | Review test results and sign-off    |

---

## 📆 Timeline

| Phase                  | Duration |
| ---------------------- | -------- |
| Test Case Writing      | 2 days   |
| Test Execution Cycle 1 | 2 days   |
| Regression Cycle       | 1 day    |
| Final Review & Report  | 1 day    |

---

## ✅ Final Deliverable

* Word-formatted execution report (auto-generated)
* Power BI summary dashboard (if data exported)
* GitHub test summary and bug log (via Issues)

---

> 🔍 “A test plan is not just a document—it's a QA commitment to deliver confidence.”
