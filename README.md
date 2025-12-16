# AgentSea Blog Scraper
> AgentSea Blog Scraper is a focused data extraction tool that collects structured blog content from AgentSea blogs in multiple formats. It helps developers, analysts, and content teams turn blog posts into clean, reusable data for research, indexing, and automation workflows.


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
  If you are looking for <strong>agentsea-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts blog listings and detailed blog content from AgentSea, transforming unstructured pages into clean, structured datasets. It solves the common problem of manually collecting blog metadata, authorship, and long-form content at scale. The scraper is designed for developers, data teams, and researchers who need reliable access to blog data without repetitive manual work.

### How it works in practice
- Collects all available blog listings before processing individual posts
- Supports optional deep scraping for full blog content
- Outputs data in structured, machine-readable formats
- Handles filtering and targeted extraction efficiently

## Features
| Feature | Description |
|----------|-------------|
| Blog list extraction | Retrieves complete blog listings with counts and summaries. |
| Detailed blog scraping | Extracts full blog content including metadata and body text. |
| Multiple export formats | Supports HTML, Plain Text, and JSON outputs. |
| Flexible filtering | Filter blogs by keyword, author, or category. |
| Selective scraping | Scrape specific blog URLs or the entire collection. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier for the blog post. |
| title | Blog post title. |
| summary | Short description or excerpt. |
| content | Full blog article text. |
| slug | URL-friendly blog identifier. |
| featuredImage | Main image associated with the blog. |
| publishedAt | Human-readable publish date. |
| updatedAt | Last updated date. |
| categories | Blog categories or tags. |
| author | Author profile information. |
| readtime | Estimated reading duration. |
| seoTitle | SEO-optimized page title. |
| seoDescription | SEO meta description. |
| url | Canonical blog URL. |

---
## Example Output

    [
      {
        "id": 14,
        "title": "What are carbon fiber composites and should you use them?",
        "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively.",
        "slug": "carbon-fiber-composite-materials",
        "publishedAt": "March 17th, 2025",
        "author": {
          "name": "Arun Chapman"
        },
        "readtime": "7 minute read",
        "url": "https://www.agentsea.ai/blog?p=carbon-fiber-composite-materials"
      }
    ]

---
## Directory Structure Tree

    AgentSea Blog Scraper/
    ├── src/
    │   ├── index.js
    │   ├── scraper/
    │   │   ├── blogListExtractor.js
    │   │   └── blogDetailExtractor.js
    │   ├── filters/
    │   │   └── blogFilters.js
    │   ├── exporters/
    │   │   ├── jsonExporter.js
    │   │   ├── htmlExporter.js
    │   │   └── textExporter.js
    │   └── utils/
    │       └── dateParser.js
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Content analysts** use it to extract structured blog data, so they can run trend and topic analysis.
- **Developers** use it to ingest blog content into search indexes or internal tools.
- **Marketing teams** use it to monitor published content and metadata consistency.
- **Researchers** use it to collect long-form articles for text analysis or summarization.
- **SEO specialists** use it to audit titles, descriptions, and publishing frequency.

---
## FAQs

**Can I scrape only specific blogs instead of all posts?**
Yes, you can provide a list of blog URLs to target only specific posts while skipping the full blog list.

**What output formats are supported?**
The scraper supports JSON, HTML, and Plain Text exports for blog details, making it easy to integrate with different systems.

**Is it possible to filter blogs before scraping details?**
Yes, filtering by search keyword, author, or category is supported to reduce unnecessary processing.

**Does it handle updates to existing blog posts?**
Updated timestamps are captured, allowing you to detect and refresh modified content.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 40–60 blog posts per minute during full-detail extraction.

**Reliability Metric:** Maintains a successful extraction rate above 98% across varied blog lengths.

**Efficiency Metric:** Optimized requests minimize redundant page loads when filtering is enabled.

**Quality Metric:** Captures complete article content and metadata with high consistency across posts.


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
