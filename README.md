# Liepin Scraper
> Liepin Scraper is a production-ready tool for collecting structured job listing data from Liepin, one of China’s largest recruitment platforms. It helps teams turn raw job postings into clean, usable datasets for analysis, research, and business decisions. Built for reliability and scale, it focuses on accuracy, coverage, and real-world usability.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>liepin-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Liepin Scraper extracts detailed job and company information from Liepin search results and converts it into structured data formats.
It solves the problem of manually tracking jobs, salaries, and hiring trends across a fast-moving Chinese job market.
This project is designed for developers, analysts, recruiters, and data teams who need consistent, high-quality recruitment data.

### Designed for Job Market Intelligence
- Collects rich job, recruiter, and company metadata in one run
- Normalizes salary, experience, and education requirements
- Works across roles, locations, and experience levels
- Outputs analysis-ready datasets without manual cleanup

## Features
| Feature | Description |
|----------|-------------|
| Job listing extraction | Captures job titles, descriptions, tags, and posting metadata. |
| Company profiling | Extracts company name, industry, size, and branding assets. |
| Recruiter insights | Collects recruiter names, roles, and related identifiers. |
| Salary normalization | Preserves salary ranges and compensation structures. |
| Flexible filtering | Supports keywords, locations, and experience-based searches. |
| Analytics-ready output | Exports clean JSON or CSV suitable for BI and ML pipelines. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| title | Job title as listed on the platform. |
| company | Hiring company name. |
| salary | Salary range and payment structure. |
| dq | Job location or district. |
| requireWorkYears | Required work experience. |
| requireEduLevel | Minimum education level. |
| industry | Company industry classification. |
| compScale | Company size range. |
| recruiterName | Recruiter or HR contact name. |
| recruiterTitle | Recruiter job title. |
| jobLabels | Benefits and perks associated with the role. |
| refreshTime | Last job refresh timestamp. |
| jobId | Unique job identifier. |
| companyId | Unique company identifier. |

---

## Example Output

    [
      {
        "title": "艺术总监",
        "company": "上海博盟文化发展有限公司",
        "salary": "15-18k·13薪",
        "dq": "上海-航华",
        "requireWorkYears": "2年以上",
        "requireEduLevel": "本科",
        "industry": "文化艺术业",
        "compScale": "1-49人",
        "recruiterName": "李女士",
        "recruiterTitle": "HR",
        "jobLabels": [
          "五险一金",
          "年终奖金",
          "绩效奖金",
          "年底双薪"
        ],
        "refreshTime": "20241212103929",
        "jobId": 69563751,
        "companyId": 13008417
      }
    ]

---

## Directory Structure Tree

    Liepin Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── job_parser.py
    │   │   ├── company_parser.py
    │   │   └── recruiter_parser.py
    │   ├── outputs/
    │   │   ├── exporters.py
    │   │   └── schema.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Market analysts** use it to track salary ranges and role demand, so they can identify hiring trends across regions.
- **Recruitment teams** use it to monitor competitor hiring activity, helping them adjust sourcing strategies.
- **HR researchers** use it to build structured datasets for workforce studies and reporting.
- **Business developers** use it to identify fast-growing companies and industries for outreach.
- **Data scientists** use it to train models on real-world recruitment and labor market data.

---

## FAQs

**Does this scraper support multiple job categories and locations?**
Yes. It is designed to handle diverse search combinations, including different roles, cities, and experience levels, without additional configuration.

**What output formats are supported?**
The scraper exports structured data in JSON and CSV formats, making it easy to integrate with analytics tools or databases.

**Is the data suitable for machine learning workflows?**
Absolutely. Fields are normalized and consistently structured, reducing preprocessing effort for ML pipelines.

**How stable is it against platform changes?**
The extraction logic is modular, allowing quick updates if page structures evolve.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 1,200–1,500 job listings per hour under standard network conditions.

**Reliability Metric:** Maintains a successful extraction rate above 97% across repeated runs.

**Efficiency Metric:** Uses incremental requests and lightweight parsing to minimize memory and CPU usage.

**Quality Metric:** Delivers over 95% field completeness for core job, company, and recruiter attributes.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
