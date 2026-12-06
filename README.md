# 🐞 Jisr Mobile App – Bug Report

![Testing](https://img.shields.io/badge/Testing-Manual%20%7C%20Exploratory-blue)
![Platform](https://img.shields.io/badge/Platform-iOS%20(iPhone%2012)-lightgrey)
![Bugs](https://img.shields.io/badge/Bugs%20Reported-10-red)
![High](https://img.shields.io/badge/High%20Severity-5-critical)

Exploratory and functional testing of **Jisr**, an HR and attendance mobile app, on iPhone 12 in September 2025.
Each bug is documented with preconditions, steps to reproduce, expected vs actual result, severity, priority and screenshot evidence.

**Tester:** Reham Hesham · [LinkedIn](https://www.linkedin.com/in/reham--hesham/)

📄 **[Bug Report (Excel)](Jisr_Bug_Report.xlsx)** · **[Bug Report (PDF)](Jisr_Bug_Report.pdf)** · **[Screenshots](screenshots/)**

---

## 📊 Summary

```mermaid
pie showData
    title Bugs by severity
    "High" : 5
    "Medium" : 3
    "Low" : 2
```

| Area | Bugs |
|------|-----:|
| Attendance (fingerprint check-in, time correction) | 3 |
| Requests (leave, exit & re-entry) | 2 |
| Settings – language | 1 |
| Announcements | 1 |
| Home | 1 |
| Profile | 1 |
| General UI | 1 |
| **Total** | **10** |

---

## 🐞 Bugs

| ID | Title | Severity | Priority | Evidence |
|----|-------|----------|----------|----------|
| BUG-01 | Back arrow on Time Correction screen doesn't work; user can't cancel | 🔴 High | High | [Screenshot](screenshots/BUG-01_time_correction_back_arrow.jpg) |
| BUG-02 | Fingerprint check-in fails silently in Low Data Mode | 🔴 High | High | – |
| BUG-03 | App language resets to default in Low Data Mode | 🟠 Medium | Medium | – |
| BUG-04 | App doesn't rotate to landscape | 🟡 Low | Low | – |
| BUG-05 | Announcements empty state shown in English in the Arabic UI, with a typo | 🟡 Low | Medium | [Screenshot](screenshots/BUG-05_announcements_language.jpg) |
| BUG-06 | Request card on Home has overlapping text | 🟠 Medium | Medium | [Screenshot](screenshots/BUG-06_request_card_overlap.jpg) |
| BUG-07 | Raw API error `Parameter leave_request[leave_type_id] is required` shown to the user | 🔴 High | High | [Screenshot](screenshots/BUG-07_leave_request_api_error.jpg) |
| BUG-08 | Exit & Re-entry "Required before" date accepts a past date | 🟠 Medium | Medium | [Screenshot](screenshots/BUG-08_past_date_accepted.jpg) |
| BUG-09 | Close (X) button on Change Password sheet is stuck | 🔴 High | High | [Screenshot](screenshots/BUG-09_change_password_close_button.jpg) |
| BUG-10 | Fingerprint check-in lost if the app is closed right after checking in | 🔴 High | High | – |

Full steps to reproduce, expected and actual results are in the [Excel report](Jisr_Bug_Report.xlsx).

---

## 🛠️ Techniques used

- **Exploratory testing** of core HR flows: attendance, leave requests, profile
- **Network condition testing:** iOS Low Data Mode
- **Interrupt testing:** closing the app immediately after a fingerprint check-in
- **Localization testing:** Arabic UI consistency
- **Input validation:** past dates, required fields
- **UI testing:** layout overlap, navigation controls, screen rotation

---

## 🧭 Severity definitions

| Severity | Meaning |
|----------|---------|
| 🔴 High | Blocks a core flow (attendance, requests, navigation) or loses user data |
| 🟠 Medium | Feature works but gives a wrong or confusing result; a workaround exists |
| 🟡 Low | Cosmetic or minor issue with little impact on the user |

---

## 🔗 More QA projects

- [Manual Testing – EspoCRM](https://github.com/RehamHesham224/Manual-Testing-EspoCRM-QA-Project): full test cycle for a CRM, with a test plan, 195 scenarios, 33 test cases, a bug report and a summary report
- [Bug Reporting – Udemy Website](https://github.com/RehamHesham224/Udemy-Website-Bug-Report): Arabic (RTL) localization and network bugs in the Udemy video player
- [SauceDemo Selenium Automation](https://github.com/RehamHesham224/saucedemo-selenium-automation): UI test automation with Selenium

---

## ℹ️ Disclaimer

Independent testing as an end user of the Jisr iOS app in September 2025, for portfolio purposes.
Not affiliated with or endorsed by Jisr. Some issues may have been fixed in later versions.
Personal data visible in screenshots has been redacted.
