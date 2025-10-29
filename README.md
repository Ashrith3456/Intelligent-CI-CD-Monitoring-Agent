# Intelligent-CI-CD-Monitoring-Agent


## Project Overview
This project simulates an **Intelligent CI/CD Monitoring Agent** that automatically analyzes build and test logs, classifies statuses, and provides actionable recommendations to improve deployment efficiency and reliability.

---

## Problem Statement
Manual monitoring of CI/CD pipelines is time-consuming and error-prone. Developers often struggle to quickly identify build failures, test errors, or warnings, which can lead to delays, downtime, and reduced productivity. This project addresses these challenges by providing an automated monitoring solution.

---

## Solution
- Reads CI/CD logs from a `.txt` file (or direct input).  
- Classifies each build as **Success, Failed, or Warning**.  
- Generates **recommended actions** for developers based on log analysis.  
- Exports results to **Excel (`cicd_analysis_report.xlsx`)** for easy reporting and tracking.  
- Designed for **future AI/ML enhancements** to predict build failures and optimize pipeline efficiency.

---

## Features
- Automated classification of CI/CD logs.  
- Actionable recommendations for build failures and warnings.  
- Excel report generation for project tracking.  
- Simple Python implementation, easily extendable for real-world CI/CD tools like Jenkins or GitHub Actions.

---

## Tools & Libraries
- Python 3.x  
- Pandas (for data manipulation)  
- OpenPyXL (for Excel export)  
- Google Colab (optional for online execution)

---

## How to Use
1. Prepare a CI/CD log file (`cicd_logs.txt`) with build results.  
2. Upload the file to Google Colab or use local Python environment.  
3. Run the notebook/script to analyze logs.  
4. Download the generated Excel report.  

---

## Sample Output
| Build_ID  | Log                                | Status  | Recommended_Action                     |
|-----------|------------------------------------|---------|----------------------------------------|
| Build_001 | Build #101 SUCCESS                 | Success | No action required                      |
| Build_002 | Build #102 FAILED - Compilation... | Failed  | Investigate build/test logs immediately |
| Build_003 | Build #103 SUCCESS                 | Success | No action required                      |
| ...       | ...                                | ...     | ...                                     |

---

## Future Enhancements
- Integrate AI/ML for **predictive build failure analysis**.  
- Real-time integration with **Jenkins, GitHub Actions, or GitLab CI**.  
- Generate **interactive dashboards** for DevOps monitoring.

---

## Author
**Baruri Ashrith Sharma**  
- Email: ashrithbaruri@gmail.com  
- Location: Karlskrona, Sweden  
- GitHub: [Your GitHub Profile Link]
