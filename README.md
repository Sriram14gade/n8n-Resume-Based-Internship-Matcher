🤖 AI Resume-Based Internship Matcher & Verification Bot

An AI-Powered Internship Discovery, Resume Matching & Scam Detection Automation System

An n8n automation workflow built using Google Gemini, Tavily Search API, and Telegram. It accepts a resume PDF in Telegram, searches for internship listings, and returns AI-ranked suggestions. This repository contains the workflow export and documentation, not a standalone web application.

Candidates can upload their PDF resumes directly through Telegram. The workflow automatically extracts candidate information, identifies technical skills and projects, discovers relevant internship opportunities, evaluates skill alignment, filters suspicious listings, and delivers a ranked list of opportunities with application links and personalized cover notes.

The goal is to make internship discovery smarter, faster, and more transparent through AI-powered workflow automation.

---

🚀 Key Features

📄 1. Intelligent Resume Parsing

- Accepts PDF resumes directly through Telegram.
- Automatically downloads uploaded documents using the Telegram Trigger node.
- Extracts resume content using n8n's Extract From File node.
- Identifies technical skills, programming languages, tools, certifications, and projects.

🔍 2. Real-Time Internship Discovery

- Integrates with the Tavily Search API to discover internship opportunities.
- Searches across platforms such as:
  - LinkedIn Jobs
  - Internshala
  - Unstop
  - Wellfound
- Retrieves relevant job descriptions, source URLs, and available listing information.

🛡️ 3. Source and Fee-Risk Screening

- Accepts application URLs only over HTTPS from LinkedIn, Internshala, Unstop, or Wellfound domains.
- Flags listings whose search snippets mention fees or certain payment requests, and withholds those application links.
- Labels every result **UNVERIFIED**. An allowlisted domain and an AI assessment do not establish that an employer or listing is authentic.
- Treats resume and search-result text as untrusted input; model output can select only IDs from the filtered search results.

This is a screening aid, not a guarantee of employer authenticity. Fee detection is a conservative keyword heuristic and can produce false positives or miss indirect payment requests.

🧠 4. AI-Powered Resume Matching & Ranking

- Uses Google Gemini through the n8n AI Agent.
- Compares candidate skills, projects, and experience against internship requirements.
- Generates an AI-estimated match score between 0–100%.
- Ranks opportunities from highest to lowest relevance.
- Ensures the #1 recommendation represents the strongest skill alignment.

✍️ 5. Personalized Application Assistant

- Generates customized application cover notes.
- Creates a concise, two-line response to "Why should we hire you?"
- Includes direct application links whenever available.
- Supports semi-automated applications while keeping final submission under the candidate's control.

🔄 6. Multi-User Telegram Integration

- Supports dynamic Telegram chat routing.
- Responds to the correct candidate using their chat ID.
- Processes resume uploads through a single automated workflow.
- Delivers personalized internship recommendations to individual users.

---

🏗️ System Architecture

The workflow follows a structured automation pipeline:

             CANDIDATE
                 |
                 ▼
        Telegram Bot Interface
                 |
                 ▼
          Telegram Trigger
          (PDF Resume Upload)
                 |
                 ▼
       Validate PDF MIME type
                 |
                 ▼
          Extract From File
           (PDF Extraction)
                 |
                 ▼
          Build Search Query
           (Skill Terms)
                 |
                 ▼
           HTTP Request
          (Tavily Search API)
                 |
                 ▼
       Internship Opportunities
       LinkedIn | Internshala
       Unstop | Wellfound
                 |
                 ▼
          Split Out Node
                 |
                 ▼
        Remove Duplicates
                 |
                 ▼
           Aggregate
                 |
                 ▼
       Filter URLs and
       fee-risk signals
                 |
                 ▼
          Google Gemini
             AI Agent
                 |
                 ▼
       Validate selected IDs,
       source links, and labels
                 |
                 ▼
       Personalized Cover Note
                 |
                 ▼
        Telegram Send Message
                 |
                 ▼
       Ranked Internship Results
       + Match Scores + Apply Links

---

🛠️ Technology Stack

Technology| Purpose
n8n| Workflow automation and orchestration
Google Gemini| AI-powered resume analysis and internship matching
Tavily Search API| Real-time web search and opportunity discovery
Telegram Bot API| Resume uploads and candidate notifications
HTTP Request| API integration and data retrieval
PDF Extraction| Resume text extraction
JavaScript Expressions| Dynamic data handling and chat routing

## 🔐 Setup and Security

1. Import `resume-internship-matcher-workflow . json` into your n8n instance.
2. Configure credentials in n8n for Tavily, Google Gemini, and Telegram. The workflow export contains credential references, not API keys; credential IDs may need to be reselected after import.
3. Configure n8n execution-data retention so resume text and model outputs are not retained longer than necessary. Restrict access to the workflow and execution logs.
4. The workflow rejects non-PDF Telegram messages with an upload instruction. Test with a non-sensitive sample PDF and verify that the bot responds in the intended private chat before enabling it for users.

The workflow requests Tavily search snippets only (`include_raw_content` is disabled), filters links to HTTPS on the supported domains, and renders links from filtered search results rather than model output. Search result snippets remain untrusted data and are still sent to Gemini for matching.

## ⚠️ Scope and Limitations

- This repository contains an n8n workflow only. It does not contain user accounts, a web dashboard, database, responsive frontend, public API, hosting configuration, or a public deployment.
- Search terms are selected from a fixed skill vocabulary; resumes using unlisted skill terminology fall back to a general software-development query.
- Verification is not independent company verification. All listings remain unverified, and the fee-language filter is heuristic.
- The workflow requires valid n8n credentials and a configured n8n instance. Those credentials and a live instance were not available in this repository, so live Telegram, Gemini, and Tavily execution has not been verified here.

---

⚙️ Core Automation Logic

Resume Processing

The Telegram Trigger downloads candidate documents; a MIME-type check routes non-PDF messages to an upload instruction before PDF extraction.

The Extract From File node converts the PDF into readable text for AI processing.

Opportunity Discovery

The workflow extracts up to five matching terms from a fixed skill vocabulary and sends only those terms (not the full resume) to Tavily with the supported job-source domains.

AI Evaluation

Google Gemini evaluates the retrieved opportunities using:

- Technical skill alignment
- Project relevance
- Required qualifications
- Experience requirements
- Internship role relevance
- Listing authenticity indicators

Ranking Algorithm

Each opportunity receives a match score from 0 to 100.

The AI Agent organizes the results in descending order based on their calculated match scores.

Telegram Response

The final results are delivered through Telegram using dynamic chat routing.

Example expression:

{{ $('Telegram Trigger').item.json.message.chat.id }}

🎯 Project Objectives

- Automate manual internship searching.
- Reduce the time spent identifying relevant opportunities.
- Improve resume-to-role alignment.
- Identify potentially suspicious internship listings.
- Provide personalized application assistance.
- Demonstrate practical applications of AI agents and workflow automation.

---

🔮 Future Enhancements

- ATS-based resume analysis and optimization.
- Automated internship application tracking.
- Gmail integration for internship updates.
- Daily internship notifications.
- Advanced scam detection using multiple verification signals.
- Candidate profile management and persistent memory.
- Dashboard for tracking applications and match history.
- Support for DOCX resumes and additional job platforms.

---

💡 Real-World Applications

This project can be useful for:

- College students searching for internships.
- Freshers exploring entry-level opportunities.
- Job seekers looking for skill-aligned positions.
- Career guidance platforms.
- Placement and training departments.

---

👨‍💻 Developer

Sriram Gade

AI & Automation Enthusiast | Python Developer | Aspiring AI Engineer

Interested in building practical AI-powered applications, intelligent automation workflows, and real-world solutions using Generative AI.

---

⭐ Project Highlights

AI Resume Analysis + Live Internship Discovery + Intelligent Matching + Authenticity Screening + Telegram Automation

Built to simplify internship discovery through intelligent automation.

If you find this project useful, consider giving the repository a ⭐ Star!
<img width="1527" height="455" alt="Screenshot 2026-12-16 182809" src="https://github.com/user-attachments/assets/de935627-8025-4b1e-80b4-e1393f46e5b3" />
