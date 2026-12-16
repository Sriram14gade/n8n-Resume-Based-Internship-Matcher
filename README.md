🤖 AI Resume-Based Internship Matcher & Verification Bot

An AI-Powered Internship Discovery, Resume Matching & Scam Detection Automation System

An intelligent, resume-driven automation system built using n8n, Google Gemini, Tavily Search API, and Telegram that simplifies internship discovery through AI-powered resume analysis, real-time opportunity sourcing, relevance scoring, and authenticity screening.

Candidates can upload their PDF resumes directly through Telegram. The workflow automatically extracts candidate information, identifies technical skills and projects, discovers relevant internship opportunities, evaluates skill alignment, filters suspicious listings, and delivers a ranked list of opportunities with application links and personalized cover notes.

The goal is to make internship discovery smarter, faster, and more transparent through AI-powered workflow automation.

---

📸 Workflow & Live Output Preview

1. n8n Automation Workflow

Visual representation of the complete automation pipeline.

"n8n Workflow Canvas" (./workflow-canvas.png)

2. Telegram Bot Output

Example of AI-generated internship recommendations, match scores, and application information.

"Telegram Bot Output" (./telegram-output.png)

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

🛡️ 3. Internship Authenticity & Scam Screening

- Evaluates internship descriptions and application URLs.
- Identifies suspicious fee-based training programs and misleading opportunities.
- Flags potentially unverified or suspicious listings.
- Classifies opportunities using:
  - Verified Official
  - Caution
- Provides source platform information for better transparency.

Note: Verification labels indicate automated screening results, not guaranteed employer authenticity.

🧠 4. AI-Powered Resume Matching & Ranking

- Uses Google Gemini through the n8n AI Agent.
- Compares candidate skills, projects, and experience against internship requirements.
- Generates a match score between 0–100%.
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
          Extract From File
           (PDF Extraction)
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
          Google Gemini
             AI Agent
                 |
        ┌────────┴────────┐
        ▼                 ▼
   Skill Matching    Scam Screening
        |                 |
        └────────┬────────┘
                 |
                 ▼
         Match Score & Ranking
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

---

⚙️ Core Automation Logic

Resume Processing

The Telegram Trigger receives the candidate's PDF resume and downloads it as binary data.

The Extract From File node converts the PDF into readable text for AI processing.

Opportunity Discovery

Tavily Search API retrieves internship-related search results based on the candidate's skills and relevant job categories.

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
