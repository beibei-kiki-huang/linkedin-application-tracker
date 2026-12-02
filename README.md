# LinkedIn Compass

**Resume matching & application tracking · Product concept with an interactive prototype**

USC Marshall **MOR 530: Strategic Leadership in Product Management** · Fall 2026 · Team 3: Olivia Wang, Kiki Huang, Lisa Le, Yash Gupta

Original Smart Application Tracker concept and prototype development: Kiki Huang.

**Live prototype:** https://beibei-kiki-huang.github.io/linkedin-application-tracker/

| 1. Match | 2. Improve | 3. Track |
|---|---|---|
| ![Job page with a 56% resume match score](assets/screenshots/1-match-score.png) | ![AI Resume Editor: confirmed skills raise the match to 89%](assets/screenshots/2-ai-resume-editor.png) | ![Job tracker showing the resume version sent and its match score](assets/screenshots/3-job-tracker.png) |
| Google Data Analyst: 56% match with *Data Analyst – v1* | Confirmed skills are added; the live preview rises to 89% | Applied with *Data Analyst – v2*; the tracker records the version and score |

LinkedIn Compass brings resume matching, AI-assisted resume improvement and cross-platform application tracking into one connected job-search experience centered on LinkedIn Jobs. Users choose the right resume for each job, improve it through suggestions they approve, and track applications submitted both on LinkedIn and on external company websites.

## How the project evolved

**1. My individual concept (Sep–Oct 2026): Smart Application Tracker**

The project started from my own idea. Job seekers apply on LinkedIn, company career sites, Indeed and Handshake, and they lose track of what they applied to. I interviewed a job seeker who used four or more channels, kept an Excel tracker he rarely updated, and didn't want to give an app access to his Gmail. From that I wrote:
- a PRD,
- a PR-FAQ,
- a leadership memo,
- a Lean Canvas,
- and a first clickable prototype.

The concept: optional Gmail integration suggests application records and status updates for the user to approve, and Premium shows "you may have applied to this job on another website" alerts.

**2. Team product (Nov 2026): LinkedIn Compass**

The team scored all four members' concepts with ICE. Olivia's resume-matching concept scored 216 and my tracker scored 168. They solve two halves of the same job, so we merged them. Smart Networking and Voice Rooms went to the backlog.

As a team we also:
- added an AI Resume Editor,
- moved the email tracker to Release 2 so privacy and accuracy get their own test,
- and wrote the combined PRD, user stories, roadmap, report and final pitch together.

## My contributions

- **Original concept:** the Smart Application Tracker idea, the customer interview, and the individual PRD, PR-FAQ, memo and Lean Canvas in [`individual-work/`](individual-work/).
- **Tracker features in Compass:** cross-platform application tracking, optional email integration, user-reviewed status updates, resume-version tracking on each application, and Premium duplicate-application alerts. Email integration, cross-platform tracking and duplicate alerts were scheduled for Release 2.
- **Interactive prototype:** I built the prototype for the combined product with AI coding tools. I owned the product requirements, user flows, UI direction, testing and iteration based on team feedback. It integrates Olivia's resume-matching concept and the team's AI Resume Editor with my original application-tracking concept.
- **Team deliverables:** co-authored with the team. They are team work, not mine alone.

## What the prototype shows

| Area | Flow |
|---|---|
| Resume & match (Olivia's concept) | Resumes labeled by target role → match score on every job → switch resumes → Match Insights (matched vs. missing skills) |
| AI Resume Editor (added by the team) | Confirm skills you already have → accept, change or reject each suggested edit → live score preview → save as a new version and apply |
| Application tracker (my concept) | Easy Apply and external applications tracked with the resume version sent → optional Gmail connection with a consent screen → review suggested updates → Premium "you may have applied elsewhere" alert |

**Current prototype vs. proposed product**

The prototype is an interactive concept demo, not a production application. A production version would need a real AI service, resume parsing, secure email integration and validated matching logic.
- Match scores are a simulated skill-overlap percentage, not a trained model.
- The prototype simulates the AI editing workflow using user-confirmed skills and notes. It does not use a live LLM, perform real resume parsing, or connect to an email backend. Email recognition and match-score calculations are simulated.
- All people, application records and emails in the prototype are fictional.
- The demo date is fixed at Dec 8, 2026.

## What's in this repo

| Path | What it is |
|---|---|
| `index.html` | Interactive prototype for LinkedIn Compass, served live on [GitHub Pages](https://beibei-kiki-huang.github.io/linkedin-application-tracker/) |
| `presentation/LinkedIn-Compass-Final-Presentation.pdf` | Final pitch deck (team) |
| `presentation/LinkedIn-Compass-Final-Presentation.pptx` | Same deck with the embedded prototype demo video and speaker notes |
| `team-deliverables/LinkedIn-Compass-Report.pdf` | Final report deck with executive summary and appendix (team) |
| `team-deliverables/LinkedIn-Compass-Report-annotated.pptx` | Report deck with full annotations in the speaker notes |
| `team-deliverables/Deliverable-1-Lean-Canvas-PRD-Backlog.pdf` | Combined Lean Canvas, PRD, ICE prioritization, roadmap and user stories (team) |
| `individual-work/` | My individual PRD, PR-FAQ, leadership memo, Lean Canvas, and the first tracker prototype (`application-tracker-prototype.html`) |
| `assets/screenshots/` | Prototype screenshots used in this README |
| `assets/early-concept-duplicate-alert.png` | Week 2 sketch of the duplicate-application alert |

The interviewee's name has been shortened to an initial in the uploaded documents.

---
*Course project. Not affiliated with or endorsed by LinkedIn. Company names in the prototype are used only as fictional examples.*
