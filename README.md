CSE103 Lab 4 — Professional Development Portfolio
Student: Tushar Raghav
Course: CSE103
University: K.R. Mangalam University
Questions covered: 4.1 to 4.6
Overview
This lab focuses on building a professional online presence and preparing a technical portfolio. It covers GitHub and LinkedIn profiles, an ATS-friendly resume, repository organisation, coding platforms, a semester-wise learning roadmap, and a live portfolio website with a presentation.
Important: Replace every placeholder (such as [username], [profile-id], [email], and [specialisation]) with your real information. Only report tasks, certificates, problems, and achievements that you have actually completed.

Question 4.1 — GitHub and LinkedIn Profiles
GitHub profile
Set up your public GitHub profile with your full name, a short technical bio, university, and relevant skills.

Suggested bio from the lab instructions:

B.Tech CSE Student | K.R. Mangalam University | Python | Linux | Git

Create a public repository whose name exactly matches your GitHub username. Its README.md becomes your GitHub Profile README.

The Profile README should include:
- A short introduction and education details.
- Current learning areas and technical interests.
- A technical skills table.
- Featured project links.
- LinkedIn and professional email links.
LinkedIn profile
Complete your LinkedIn profile with:
- A clear professional photograph.
- A specific headline.
- A 3–4 sentence About section.
- Education and demonstrable skills.
- The CSE103 lab project under Projects.
Record and verify both public profile URLs:
- GitHub: https://github.com/<your-username>
- LinkedIn: https://www.linkedin.com/in/<your-profile-id>
Question 4.2 — Technical Resume
Prepare an ATS-friendly, one-page, single-column PDF resume.

The six sections specified in the lab are:
1. Header — name, phone, email, LinkedIn, GitHub, and city/state.
2. Education — degree, branch, university, expected graduation, and CGPA only if it is 7.0 or above.
3. Technical Skills — only skills you can demonstrate.
4. Projects — project name, technologies, concise description, outcome, and repository link.
5. Certifications & Achievements — genuine, verifiable entries only.
6. Extra-curricular — technical clubs, hackathons, or volunteering, if applicable.
Formatting requirements
- Exactly one page and one column.
- Arial or Calibri; 10–11 pt body text and 16–18 pt name.
- 0.5-inch margins.
- Export as PDF named my_resume_v1.pdf.
- Do not include date of birth, father's name, home address, photograph, or an Objective statement.
- Use consistent Month Year dates and action verbs in bullet points.
Upload to the lab repository
cd ~/cse103_lab/LAB3/my_first_repo
cp ~/Downloads/my_resume_v1.pdf .
git add my_resume_v1.pdf
git commit -m "docs: add initial resume PDF version 1"
git push
Record the direct GitHub URL to the uploaded PDF in the lab record.
Question 4.3 — Organise Project Repositories
Navigate to the existing CSE103 repository and create a standard project structure:
cd ~/cse103_lab/LAB3/my_first_repo
mkdir -p src tests docs
Move the main Python file if it exists, then create the starter files:
mv main.py src/main.py
echo '# Unit tests will be added in future semesters.' > tests/test_main.py
Create docs/setup.md with prerequisites and run instructions. The intended repository structure is:
my_first_repo/
├── README.md
├── .gitignore
├── CHANGELOG.md
├── LICENSE
├── requirements.txt
├── src/
│   └── main.py
├── tests/
│   └── test_main.py
└── docs/
    └── setup.md
Some files in this structure are optional or conditional, as described in the lab manual.

Commit and push the reorganisation:
git add -A
git commit -m "chore: reorganise into standard src/tests/docs layout"
git push
Repository metadata and .gitignore
Add the repository description and topics through GitHub's About settings. The lab suggests topics such as:

python linux git github shell-scripting cse103 student-project

Update .gitignore with Python bytecode, virtual environments, build outputs, editor settings, OS files, logs, and temporary files. Then commit:
git add .gitignore
git commit -m "chore: update .gitignore with full Python and OS template"
git push
Portfolio index repository
Create a public, initially empty repository named developer-portfolio, then clone it:
git clone https://github.com/<username>/developer-portfolio.git
cd developer-portfolio
Create a README.md that acts as a central repository index. Include project links, descriptions, technology stacks, status, current skills, a learning roadmap link, and a progress tracker link.

Push the portfolio README:
git add README.md
git commit -m "feat: initialise developer portfolio index"
git push -u origin main
Pin the CSE103 lab repository and developer-portfolio on your GitHub profile.
Question 4.4 — Explore Coding Platforms
Create profiles and attempt the introductory activities listed in the lab manual.
Platform	Initial activities
HackerRank	“Say Hello, World!”, “Python If-Else”, and “Arithmetic Operators”; attempt the Python (Basic) skill test
LeetCode	Attempt Two Sum (#1) and Palindrome Number (#9), then review the editorials
freeCodeCamp	Start Responsive Web Design; complete the specified Cat Photo App and Cafe Menu steps


Record your actual profile URLs, attempted problems, completion status, and certificate status.

Create PROGRESS.md in developer-portfolio and update it with your real progress. The tracker should include:
- HackerRank profile, problems attempted, skill-test status, and certificate link if earned.
- LeetCode profile, Easy problems attempted/solved, and Medium problems attempted.
- freeCodeCamp profile, current track, and completed steps.
- Weekly goals and monthly milestones.
Commit and push the tracker:
git add PROGRESS.md
git commit -m "docs: add coding platform progress tracker"
git push
Question 4.5 — Semester-wise Learning Roadmap
Assess your starting proficiency honestly on the lab's 1–4 scale:
- 1 — No knowledge
- 2 — Beginner
- 3 — Intermediate
- 4 — Advanced
Rate Python, Linux/Bash, Git/GitHub, DSA, databases, and web development. Choose one primary specialisation track for Semester 5 onwards:
- Track A: Software / Full-Stack Development
- Track B: Data Science & AI / ML
- Track C: Cybersecurity
- Track D: DevOps & Cloud Engineering
The six-semester roadmap in the lab progresses through:
Semester	Theme	Example deliverable
1	Foundations	CSE103 lab portfolio and GitHub profile
2	Core Computer Science	DSA implementation repository
3	Intermediate	Student Record Management System
4	Intermediate-Advanced	Full-stack mini application
5	Specialisation	Two domain projects and internship target
6	Industry Ready	Capstone project and placement preparation


Customise the roadmap with your actual semester subjects, chosen track, a project idea you genuinely want to build, three concrete monthly targets, and a faculty member or senior you plan to approach as a mentor.

Save it as LEARNING_ROADMAP.md in developer-portfolio, then commit:
git add LEARNING_ROADMAP.md
git commit -m "docs: add personalised 6-semester learning roadmap"
git push
Question 4.6 — Portfolio Website and Presentation
Build an index.html website in the developer-portfolio repository. The lab template includes:
- Introduction and About Me.
- Featured project cards.
- Technical skills table.
- Certifications and progress.
- Learning roadmap link.
- Contact links.
Replace all template placeholders with accurate personal details and working links.
Deploy using GitHub Pages
Commit and push the website:
git add index.html
git commit -m "feat: add portfolio website homepage with skills and project cards"
git push
On GitHub, open the developer-portfolio repository and go to Settings → Pages. Select Deploy from a branch, choose main and / (root), then save.

The expected site URL format is:

https://<your-username>.github.io/developer-portfolio

After deployment, open the site and check that its sections and links work. Add the URL to your GitHub profile, LinkedIn contact information, and lab record.
Prepare the 8–10 minute presentation
The lab suggests this presentation structure:
Time	Section	What to demonstrate
0:00–1:00	Introduction	Name, course, and technical interest
1:00–3:00	Skills and profiles	GitHub Profile README, certificate if earned, LinkedIn
3:00–6:00	Live project demo	Repository structure, Git history, shell script, API interaction
6:00–8:00	Roadmap and goals	Learning roadmap, progress tracker, chosen specialisation
8:00–9:00	Portfolio website	About, project cards, skills, and contact sections
9:00–10:00	Conclusion	Reflection and questions


Practise the presentation at least twice with a timer, and once in front of a classmate if possible. Prepare the required browser tabs and terminal before presenting.
Suggested Repository Layout
developer-portfolio/
├── README.md
├── PROGRESS.md
├── LEARNING_ROADMAP.md
└── index.html

cse103-lab-LAB3/
├── README.md
├── .gitignore
├── my_resume_v1.pdf
├── src/
├── tests/
└── docs/
This is a suggested overview based on the lab tasks. Keep the actual repository contents consistent with the files you have created and committed.
Final Submission Checklist
- [ ] GitHub profile completed and Profile README published.
- [ ] LinkedIn profile completed and public URL recorded.
- [ ] One-page ATS-friendly resume exported as my_resume_v1.pdf and uploaded.
- [ ] CSE103 repository organised into src/, tests/, and docs/.
- [ ] Repository description, topics, and .gitignore updated.
- [ ] Public developer-portfolio repository created and pinned.
- [ ] Coding platform profiles created and actual progress recorded.
- [ ] PROGRESS.md committed.
- [ ] Personalised LEARNING_ROADMAP.md committed.
- [ ] Portfolio website deployed and checked on GitHub Pages.
- [ ] 8–10 minute presentation practised at least twice.
End of README
