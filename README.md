<a name="top"></a>
<div align="center">

<a href="https://azharalidayo.me/"><img width="100%" src="https://raw.githubusercontent.com/AzharDayo/AzharDayo/main/assets/indus.svg" alt="Azhar Ali · Software Developer · Mobile, cybersecurity and AI · Animated railway crossing in Sukkur at dusk"></a>

**Software Developer & Mobile App Specialist**

Computer Science · Sukkur IBA University · Pakistan 🇵🇰

**[Open to remote work worldwide](https://azharalidayo.me/#contact)**

<a href="https://azharalidayo.me/"><img height="30" alt="Portfolio" src="https://img.shields.io/badge/Portfolio-60E5CE?style=for-the-badge&amp;logo=vercel&amp;logoColor=081523"></a>
<a href="https://www.linkedin.com/in/azhar-ali-994242330"><img height="30" alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-155DA8?style=for-the-badge"></a>
<a href="mailto:azharalidayo10@gmail.com"><img height="30" alt="Email me" src="https://img.shields.io/badge/Email-FFB474?style=for-the-badge&amp;logo=gmail&amp;logoColor=081523"></a>

</div>

<p align="center">
  <a href="#project-lab">Projects</a> &nbsp; / &nbsp; <a href="#github-activity">Activity</a> &nbsp; / &nbsp; <a href="#toolkit">Tech stack</a> &nbsp; / &nbsp; <a href="#recognition">Recognition</a>
</p>

<a href="#toolkit"><img width="100%" src="https://raw.githubusercontent.com/AzharDayo/AzharDayo/main/assets/signal.svg" alt="A signal travels from a mobile app through a security check to a neural network. View my toolkit."></a>

I’m **Azhar Ali**. I build desktop tools, games and cross-platform mobile apps. My core languages are **C++, Java and Python**. I use Kali Linux for development and testing.

As a [freelance developer](https://azharalidayo.me/#experience), I work directly with clients from the first conversation to deployment. I design mobile interfaces, track down performance issues and maintain apps after launch. My experience also includes a software engineering internship at **10Pearls**.

## Project lab

### [Selected work from my portfolio ↗](https://azharalidayo.me/#projects)

| Project | What I worked on |
| --- | --- |
| **Snake** · Java | Wrote the game loop with progressive difficulty, collision detection and live scoring. |
| **Chess** · Java | Built a turn-based graphical interface with legal-move validation and checkmate detection. |
| **Currency Converter** · C++ | Integrated live exchange rates and handled invalid amounts and failed API requests. |
| **Job Portal** · Mobile concept | Designed separate flows for employers to post jobs and candidates to track applications. |
| **Instant Messaging** · Mobile | Used sockets for real-time messages, group conversations and multimedia sharing. |

### Explore the code

<p align="center">
  <a href="https://github.com/AzharDayo/Simple-Gemini-API-Chatbot"><img src="https://raw.githubusercontent.com/AzharDayo/AzharDayo/main/assets/gemini.svg" width="32%" alt="Gemini chatbot repository"></a>
  <a href="https://github.com/AzharDayo/DSA"><img src="https://raw.githubusercontent.com/AzharDayo/AzharDayo/main/assets/dsa.svg" width="32%" alt="Java search algorithms repository"></a>
  <a href="https://github.com/AzharDayo/AzharAli-Portfolio"><img src="https://raw.githubusercontent.com/AzharDayo/AzharDayo/main/assets/portfolio.svg" width="32%" alt="Portfolio source"></a>
</p>

[Chatbot walkthrough](https://github.com/AzharDayo/Simple-Gemini-API-Chatbot/blob/master/PROJECT_DOCUMENTATION.md) &nbsp; · &nbsp; [Recursive vs. iterative search](https://github.com/AzharDayo/DSA/blob/main/DSA%20LAB/LAB_7/Search.java) &nbsp; · &nbsp; [Live portfolio](https://azharalidayo.me/)

**Search Lab · Find 23**

Start in the middle of `[3, 8, 12, 17, 23, 31, 42]`. How many comparisons will binary search need?

<details>
<summary><b>▶ Reveal the answer and watch the search</b></summary>

<br>

<img width="100%" src="https://raw.githubusercontent.com/AzharDayo/AzharDayo/main/assets/search.svg" alt="Three comparisons. Start at 17, go right to 31, then left to 23.">

**Three comparisons.** 17 is too small, so we keep the three numbers on its right. Their middle value, 31, is too large. That leaves 23.

</details>

<a name="oscar"></a>

### OSCAR AI · Local coding assistant

<img src="https://raw.githubusercontent.com/AzharDayo/AzharDayo/main/assets/review.svg" width="100%" alt="OSCAR AI demo. The first patch returned None for a zero average. One retry passed three tests and paused for review.">

**An empty list and a zero average are different.** In my offline demo, the first patch confused the two. OSCAR ran it in a restricted Linux process, caught the error and tested one repair. I can compare both patches before saving a copy.

<details>
<summary><b>🔬 See the failed line and the fix</b></summary>

```diff
- return sum(values) / len(values) if sum(values) else None
+ if not values:
+     return None
+ return sum(values) / len(values)
```

| Input | First patch | Repair |
| --- | --- | --- |
| `[]` | `None` | `None` |
| `[-5, 5]` | `None` | `0.0` |
| `[2, 4]` | `3.0` | `3.0` |

The demo uses scripted model replies. The tests ran in separate Linux workers.

</details>

<details>
<summary><b>🛡️ Open the security design</b></summary>

| Decision | How I handle it |
| --- | --- |
| Where does my code go? | Check the local Ollama server for cloud model tags and remote model metadata before sending source. |
| Where does a patch run? | Only inside an opt-in Docker container or a restricted Linux worker. |
| What if a test fails? | Allow one repair attempt and show both versions in the review dashboard. |
| Who can publish? | A human confirms the candidate fingerprint after Docker checks pass. The tool can open a draft PR and cannot merge it. |

</details>

<details>
<summary><b>🌐 More work in networking, web and mobile</b></summary>

- **Campus network** · Designed a three-tier network in Cisco Packet Tracer connecting multiple departments.
- **E-commerce** · Built a React and Node.js application with MySQL and role-based access control.
- **Mobile development** · Shipped 3+ Flutter apps using APIs and state management.

</details>

## GitHub activity

<a href="https://github.com/AzharDayo?tab=overview#js-contribution-activity"><img src="https://gitshine.com/card/AzharDayo?layout=snake&amp;theme=dark" width="100%" alt="Animated snake moving across Azhar’s last twelve months of contributions"></a>

<p align="center">
  <a href="https://github.com/AzharDayo?tab=overview#js-contribution-activity">Contribution history ↗</a> &nbsp; · &nbsp; <a href="https://github.com/AzharDayo?tab=repositories">Repositories ↗</a>
</p>

<a href="https://github.com/AzharDayo?tab=overview#js-contribution-activity"><img width="100%" src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=AzharDayo&amp;bg_color=0B1827&amp;color=BCDEDD&amp;line=60E5CE&amp;point=FFB474&amp;area=true&amp;area_color=158F78&amp;hide_border=true&amp;radius=15&amp;custom_title=Daily%20contributions%20%C2%B7%20Last%2031%20days" alt="Daily GitHub contributions over the last 31 days"></a>

<details>
<summary><b>🟩 Explore the green calendar and coding streaks</b></summary>

<br>

<a href="https://github.com/AzharDayo?tab=overview"><img width="100%" src="https://ghchart.rshah.org/16883e/AzharDayo" alt="Azhar’s green GitHub contribution calendar"></a>

<p align="center">
  <img width="540" src="https://streak-stats.demolab.com/?user=AzharDayo&amp;theme=dark&amp;hide_border=true&amp;background=0B1827&amp;ring=60E5CE&amp;fire=FFB474&amp;currStreakLabel=60E5CE&amp;sideLabels=BEE8E5" alt="Total contributions, current streak and longest streak">
</p>

</details>

<details>
<summary><b>🏙️ Switch to a 3D view of my year</b></summary>

<br>

<img src="https://gitshine.com/card/AzharDayo?layout=city&amp;theme=dark" width="100%" alt="A 3D contribution skyline with one building per day">

</details>

## Toolkit

[My core skills ↗](https://azharalidayo.me/#skills)

- **Computer science** · Data structures, algorithms, x86 assembly and systematic debugging
- **Mobile** · Cross-platform UI design, performance testing, deployment and maintenance
- **Web** · Responsive layouts with HTML, CSS and JavaScript

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=cpp,java,python,js,dart,cs,php,kotlin&amp;theme=dark" alt="C++, Java, Python, JavaScript, Dart, C#, PHP, Kotlin" width="420">

**Web &amp; mobile**

<img src="https://skillicons.dev/icons?i=flutter,react,nextjs,nodejs,nestjs,html,css,bootstrap&amp;theme=dark" alt="Flutter, React, Next.js, Node.js, NestJS, HTML, CSS, Bootstrap" width="420">

**Data &amp; tools**

<img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,firebase,sqlite,linux,git,figma&amp;theme=dark" alt="MySQL, PostgreSQL, MongoDB, Firebase, SQLite, Linux, Git, Figma" width="420">

</div>

<details>
<summary><b>🔍 Beyond the frameworks</b></summary>

- **Security** · Secure coding, OWASP Top 10 and access control
- **Systems** · Linux administration and network design
- **Data science** · Exploratory analysis and predictive modeling in Python
- **Digital logic** · Combinational circuits and simulation in NI Multisim

</details>

## Recognition

- **SEEF Merit Scholar** · Top 5% of my class at Sukkur IBA University
- **Prime Minister’s Laptop Scheme** · Merit recipient
- **Amn Bethak** · Led technology workshops for 50+ participants

---

<div align="center">

**Have a mobile or desktop project in mind?** [Get in touch →](https://azharalidayo.me/#contact)

[Email me](mailto:azharalidayo10@gmail.com) &nbsp; · &nbsp; [Browse my repositories](https://github.com/AzharDayo?tab=repositories) &nbsp; · &nbsp; [View my experience](https://azharalidayo.me/#experience)

English &nbsp; / &nbsp; Urdu &nbsp; / &nbsp; Sindhi

[↑ Back to Sukkur](#top)

</div>
