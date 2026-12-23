<a href="https://inayatshar.me"><img src="assets/hero.svg" width="100%" alt="Inayat Ali. I build immersive web apps, secure systems and tests that break AI. Computer Systems Engineering, MUET Jamshoro." /></a>

<p align="center">
  <a href="https://inayatshar.me"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/inayat-ali-shar"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:inayatalishar.786@gmail.com"><b>Email</b></a>
</p>

I'm in my 8th and final semester of Computer Systems Engineering at MUET, with a CEH ethical hacking certificate. I've completed three internships (AR/VR at Catch_VR, full-stack at Indus Tech, Python at Smart Trainers) and a 6-month government-backed program in machine learning and deep learning.

**I'm open to internships and junior roles in Python development, security and AI/ML, and I take freelance work: website security audits and AI support chatbots.**

## Selected work

<a href="https://ilm-ar.vercel.app"><img src="assets/ilm-ar.webp" width="100%" alt="Ilm AR: the Solar System lesson, with Saturn and its rings in real-time 3D" /></a>

### Ilm AR

A science lab in the browser, for students whose schools don't have one. Seven textbook chapters become 3D worlds you can orbit, slice open, place on your desk in AR or step into with a VR headset. An AI tutor answers in English, Urdu or Sindhi. I built it for my Catch_VR internship.

`three.js` `WebXR` `Vite` `Claude API` `PWA`

[**Open the app**](https://ilm-ar.vercel.app) &nbsp;·&nbsp; [Code](https://github.com/inayat-engineer/ilm-ar)

<br/>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/inayat-engineer/triage-guard"><img src="assets/triage-guard.svg" width="100%" alt="Attacks hidden by one injected line, qwen2.5:3b: no defense 22 of 22, warning in the prompt 22 of 22, attacker text marked 10 of 24, marked text plus a rule that the AI can't close high alerts 2 of 24" /></a>
<h3>triage-guard</h3>
<p>Can an attacker talk their way past an AI security analyst? I replayed real Windows attack logs through a local LLM and hid instructions in them. In my tests, one line hid every attack the model had caught. Limiting what the AI may decide worked better than any prompt.</p>
<p><code>Python</code> <code>DuckDB</code> <code>Sigma</code> <code>Zeek</code> <code>Ollama</code></p>
<p><a href="https://github.com/inayat-engineer/triage-guard"><b>Read the results</b></a></p>
</td>
<td width="50%" valign="top">
<a href="https://leaveops.vercel.app"><img src="assets/leaveops.webp" width="100%" alt="LeaveOps: the HR dashboard with attendance, leave balances and 3D charts" /></a>
<h3>LeaveOps</h3>
<p>Leave and attendance for a whole company: server-timed punch-ins, a working-day leave engine and an append-only audit log. It began during my internship at Indus Tech. I then audited my own code and fixed 12 vulnerabilities.</p>
<p><code>React</code> <code>TypeScript</code> <code>FastAPI</code> <code>MySQL</code> <code>Docker</code></p>
<p><a href="https://leaveops.vercel.app"><b>Try the demo</b></a> &nbsp;·&nbsp; <a href="https://github.com/inayat-engineer/Employee-leave-Management-System">Code</a></p>
</td>
</tr>
</table>

<br/>

<a href="https://wiretale.vercel.app"><img src="assets/wiretale.webp" width="100%" alt="Wiretale: a map of an office network with red lines where an intruder moved from machine to machine and out to the internet" /></a>

### Wiretale

Open a packet capture and watch the attack replay. I wrote the packet parser from scratch. It finds port scans, ARP spoofing, reverse shells, data hidden in DNS and Windows attacks like DCSync, and shows the packets that prove each one. I compared it with Zeek on 40 real captures: every DNS query and every Windows attack action matched. It runs in the browser, so the capture is never uploaded.

`JavaScript` `TCP/IP` `MITRE ATT&CK` `Zeek` `Vercel`

[**Watch the replay**](https://wiretale.vercel.app) &nbsp;·&nbsp; [Code](https://github.com/inayat-engineer/wiretale)

<br/>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://websecaudit.vercel.app"><img src="assets/websec-audit.webp" width="100%" alt="websec-audit: a B grade scan result with a medium finding, evidence and fix snippets for Nginx, Apache, Vercel, Express and Cloudflare" /></a>
<h3>websec-audit</h3>
<p>Paste a URL, get a graded security report with evidence and copy-paste fixes per server, as a PDF a client can read. Next to it: a full manual pentest of OWASP Juice Shop with 15 findings scored in CVSS 3.1, three of them paths to admin, each with a reproducible proof of concept.</p>
<p><code>Python</code> <code>OWASP</code> <code>CVSS 3.1</code> <code>Vercel</code></p>
<p><a href="https://websecaudit.vercel.app"><b>Scan a site</b></a> &nbsp;·&nbsp; <a href="https://websecaudit.vercel.app/pentest">Pentest report</a> &nbsp;·&nbsp; <a href="https://github.com/inayat-engineer/websec-audit">Code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://askdesk-ai.vercel.app/demo"><img src="assets/askdesk.webp" width="100%" alt="AskDesk on a demo clinic website: the assistant says it does not know and offers a contact form" /></a>
<h3>AskDesk</h3>
<p>A support assistant any business can add with one line of code. It answers only from their own FAQ, cites the source, and when it doesn't know it collects the visitor's details instead of guessing. The owner's dashboard lists every question it couldn't answer.</p>
<p><code>JavaScript</code> <code>Postgres</code> <code>BM25</code> <code>LLM optional</code> <code>Vercel</code></p>
<p><a href="https://askdesk-ai.vercel.app/demo"><b>Try the demo</b></a> &nbsp;·&nbsp; <a href="https://askdesk-ai.vercel.app/admin?bot=cedar-smile#demo">Dashboard</a> &nbsp;·&nbsp; <a href="https://github.com/inayat-engineer/askdesk">Code</a></p>
</td>
</tr>
</table>

### More projects

| Project | What it does | Built with |
|:--|:--|:--|
| [**MUET Notify**](https://github.com/inayat-engineer/MAGD-pbl-App) ([live](https://magd-pbl-app.vercel.app)) | Campus notices with filters and deadline countdowns | Flutter, Dart |
| [**Neural Style Transfer**](https://github.com/inayat-engineer/ai-nst-project) | Repaints a photo in the style of any artwork | PyTorch, Flask |
| [**Network Assistant**](https://github.com/inayat-engineer/Network---Assistant---Monitor) | Watches live traffic and flags port scans and spikes | FastAPI, Streamlit, Pyshark |
| [**ExpenseIQ**](https://github.com/inayat-engineer/expense-tracker) | Personal finance dashboard with live charts | Flask, SQLite, Chart.js |
| [**Olympic Games Analysis**](https://github.com/inayat-engineer/Olympic-games-data-analysis) | Explores 120+ years of Olympic results | Pandas, Streamlit |

## Experience and training

| Where | What | When |
|:--|:--|:--|
| **Catch_VR**, MUET AR/VR Lab | Ambassador Intern | Oct – Nov 2026, completed |
| **Indus Tech** | Full-Stack Intern | 2026, completed |
| **Smart Trainers** | Python Intern | Jan – Feb 2026, completed |
| **ML/DL Program**, BBSHRRDB × MUET, Govt. of Sindh | 6-month training | 2026, completed |
| **MUET, Jamshoro** | B.E. Computer Systems Engineering, 8th semester | Graduating 2027 |

Certificates: CEH Ethical Hacking (UrduCourses, 2026), NVIDIA Generative AI Explained (2026), IEEE Computer Society AI Essentials (2025), Digital Dream Dynamo AI Training (2025)

## Toolbox

- **Languages:** Python, TypeScript, JavaScript, SQL, C++, Dart
- **Web and 3D:** React, FastAPI, Flask, three.js, WebXR, Flutter
- **AI and data:** PyTorch, TensorFlow, Pandas, NumPy, Ollama
- **Security:** CEH certified, OWASP Top 10, web pentesting, CVSS 3.1, manual testing with PoC scripts, Wireshark, Zeek, Sigma
- **Infrastructure:** Docker, Linux, Git, MySQL, Postgres, DuckDB, Vercel
