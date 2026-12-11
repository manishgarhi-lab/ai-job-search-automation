# AI-Powered Job Search & Application Assistant

A rule-based job search and matching automation system built with n8n, JavaScript, REST APIs, JSON, and Google Sheets.

## 1. Project Overview

This project automates the collection, filtering, evaluation, and tracking of remote job opportunities based on a candidate's technical skills and employment preferences.

It retrieves job listings from the Remotive API, evaluates them against a configured candidate profile, calculates match scores, classifies eligibility, prevents duplicate records, and stores qualifying opportunities in Google Sheets.

**Project Type:** Self-initiated Portfolio Project  
**Platform:** n8n  
**Primary Job Source:** Remotive API  
**Data Storage:** Google Sheets  
**Processing:** JavaScript and JSON

## 2. Key Features

- Scheduled job collection.
- Remote job data retrieval through REST API.
- Individual job record processing.
- Relevant job filtering.
- Technical skill matching.
- Role relevance evaluation.
- Experience requirement assessment.
- Mandatory language validation.
- Location and working-hours evaluation.
- Match score calculation.
- Eligibility classification.
- Duplicate prevention using Job ID.
- Google Sheets integration.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| JavaScript | Business logic and scoring |
| JSON | Data processing |
| REST API | Job data collection |
| Remotive API | Remote job listings |
| Google Sheets | Job storage and tracking |

## 4. Workflow Architecture

The workflow follows this processing sequence:

1. Schedule Trigger
2. Candidate Profile
3. HTTP Request
4. Split Out
5. Filter Relevant Jobs
6. Job Eligibility & Scoring
7. IF
8. Edit Fields
9. Get Row(s) in Sheet
10. Prepare Duplicate Result
11. Merge
12. IF1
13. Append Row in Sheet

The workflow separates job collection, evaluation, duplicate checking, and data storage into individual processing stages.

## 5. Job Evaluation and Scoring

The configured maximum match score is 100 points.

| Evaluation Category | Maximum Points |
|---|---:|
| Technical Skills | 45 |
| Role Relevance | 25 |
| Experience | 20 |
| Location | 10 |
| **Total** | **100** |

### Match Classification

| Score | Classification |
|---|---|
| 70–100 | Strong Match |
| 50–69 | Possible Match |
| Below 50 | Low Match |

Eligibility rules are evaluated separately. Mandatory rejection conditions can override a high match score.

## 6. Eligibility Classification

The workflow uses three outcomes:

- **Eligible:** Satisfies configured eligibility conditions.
- **Needs Manual Review:** Requires human evaluation.
- **Reject:** Fails a mandatory eligibility condition.

Eligible and Needs Manual Review opportunities proceed through the main storage path. Rejected opportunities are excluded.

## 7. Duplicate Prevention

The workflow uses Job ID to check whether a job already exists in Google Sheets.

Processing:

1. Retrieve the incoming Job ID.
2. Search the existing spreadsheet.
3. Identify whether a matching record exists.
4. Skip an existing job.
5. Append a new qualifying job.

## 8. Google Sheets Database

The spreadsheet stores:

- Job ID
- Job Title
- Company Name
- Job URL
- Employment Type
- Match Score
- Role Relevance
- Experience Status
- Working Hours Status
- Employer Timezone
- Employer Working Hours
- Salary
- Location
- Date Found
- Eligibility Status
- Application Status
- Notes

## 9. Project Scope and Limitations

- Remotive is the current primary automated job source.
- API availability and data freshness depend on the provider.
- Matching currently uses configured rules and keywords.
- Some opportunities require manual review.
- Naukri.com is not directly integrated.
- The workflow does not automatically apply for jobs.
- The system does not guarantee a fixed number of relevant jobs per day.
- Working-hours compatibility may require manual confirmation.

## 10. Future Improvements

- Additional job source integrations.
- Improved input validation.
- Centralized error handling.
- Execution logging and monitoring.
- Daily job reports.
- Improved timezone evaluation.
- Advanced semantic job matching.
- Application tracking improvements.

These are planned improvements, not claims of completed functionality.

## 11. Repository Contents

- `ai-job-assistant-v1.json` — n8n workflow export.
- `workflow-overview.png.png` — workflow screenshot.
- `google-sheets-result-1.png` — spreadsheet result screenshot.
- `google-sheets-result-2.png.png` — additional spreadsheet screenshot.
- Project overview and technical documentation PDFs.

## 12. Project Status

**Status:** Working Prototype — Under Development

This is a self-initiated portfolio project demonstrating practical skills in workflow automation, API integration, JavaScript, JSON processing, business logic, and data management.

The project is not presented as a paid client deployment.

---

**Developer:** Manish Kumar  
**Repository:** https://github.com/manishgarhi-lab/ai-job-search-automation
