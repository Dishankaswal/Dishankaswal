<div align="center">
  <img src="https://media.giphy.com/media/f3iwJFOVOwuy7K6FFw/giphy.gif" 
       width="400"/>
  <h1>Hi 👋, I'm Dishank Aswal</h1>
  <h3>Full-Stack Software Engineer · Sydney, Australia</h3>
  <p>
    🏆 LeetCode Guardian · Contest Rating 2,160 · Top 1.12% globally 
    (Ranked 9,373 / 874,349)<br>
    ⚡ Codeforces Expert · Peak 1725, Current 1625 · 838 problems solved<br>
    🎓 MCS @ University of Sydney (GPA: Distinction) · BTech CS @ UPES (GPA 85.0)
  </p>
  <a href="https://dishank-aswal-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-dishank--aswal--portfolio.vercel.app-blue?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
</div>
 
---
 
## 👨‍💻 About Me
 
- 🏢 Previously **Software Engineer @ HE Comply(Previously Feezy.io)** (EdTech, Sydney) 
  and **Intern @ IBM**
- 🎓 Completed **Master of Computer Science** 
  (Software Engineering) at **University of Sydney**
- 🏫 **Academic Tutor @ USyd** — teaching COMP2017 
  (Systems Programming)
- 🏆 **Certificate of Excellence** — top project report in 
  postgraduate unit at USyd (Nov 2025)
- 💬 Ask me about **Full-Stack Development, 
  Data Structure, Algorithms, or Competitive Programming**
- 📫 Reach me at **dishankaswalau@gmail.com**
- 🌐 **Portfolio:** [dishank-aswal-portfolio.vercel.app](https://dishank-aswal-portfolio.vercel.app/)
- 🌍 Open to **Full-Stack / SWE roles** in Australia either hybrid or remote considered
 
---
## 🚀 Featured Projects
 
### 💬 [DocChat](https://github.com/Dishankaswal/DocChat) — Live: [my-docchat.netlify.app](https://my-docchat.netlify.app)
 
> AI document assistant — upload PDFs, images or text files and get
> answers with inline citations to the exact sections they came from
 
- 🔎 **Semantic search:** Gemini embeddings (768 dimensions) stored in Supabase pgvector and searched with an HNSW cosine index and a similarity threshold
- 📌 **Cited answers:** the model only sees numbered source sections and must cite them; invented citation numbers are stripped and every source expands to the exact text it came from
- 🔐 **Secure backend:** Netlify Functions verify the Supabase token, keep the Gemini key server-side and rely on Row Level Security for every document and chat
- 🛡️ **Safe handling:** server-built prompts treat document text as untrusted data, file types are checked by content, and a per-user daily quota is enforced in Postgres
- 🪂 **Graceful fallback:** if embeddings or migrations are unavailable, local ranking keeps answers cited and chat working
- 🧪 **Tested:** Vitest tests, GitHub Actions CI and an offline retrieval evaluation (27 answerable and 10 unanswerable questions)
- 🎬 **Guided demo:** try a sample document without signing in
- **Stack:** TypeScript · React · Vite · Supabase (Auth, PostgreSQL, pgvector) · Gemini API · Netlify Functions · Vitest · GitHub Actions
 
---
 
### 🏟️ [CodeArena](https://github.com/Dishankaswal/CodeArena) — Live: [codearenacontest.netlify.app](https://codearenacontest.netlify.app)
 
> Full-stack competitive programming platform inspired by
> LeetCode & Codeforces
 
- 🏁 **Contest management:** create, edit and delete contests with multiple problems, and browse upcoming, running and past contests
- ⚙️ **Online code runner:** run C++, Java, Python, JavaScript, Go and Rust code from the browser through the Piston API
- 🤖 **AI problem formatter:** paste a raw problem statement and Gemini returns a formatted HTML version
- 🗃️ **Supabase backend:** PostgreSQL and Auth for contests, problems and registrations
- 🔒 **Database access rules:** question rows are limited to contest creators and registered contestants once a contest starts, checked by automated tests against a disposable Postgres database
- 🚧 **Next:** hidden test cases and server-side judging
- **Stack:** React · Vite · Supabase · Gemini API · Piston API · Tailwind CSS
 
---
## 🏆 Competitive Programming
 
| Platform | Rating | Level | Problems Solved |
|---|---|---|---|
| LeetCode | 2,160 | Guardian (Top 1.12%) | 695+ |
| Codeforces | 1625 | Expert | 838+ |
 
<p align="center">
  <a href="https://leetcode.com/u/DishAnK_22/">
    <img src="https://img.shields.io/badge/LeetCode-Guardian%20%7C%20Rating%202%2C160%20%7C%20Top%201.12%25-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" />
  </a>
  <a href="https://codeforces.com/profile/dishank_cf">
    <img src="https://img.shields.io/badge/Codeforces-Expert%20%7C%20Peak%201725-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" />
  </a>
</p>
 
---
 
## 🔧 Tech Stack
 
<p align="left">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/express/express-original-wordmark.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" width="40" height="40"/>
  <img src="https://www.vectorlogo.zone/logos/tailwindcss/tailwindcss-icon.svg" width="40" height="40"/>
</p>
 
---
 
## 🤝 Connect
 
<p align="left">
  <a href="https://dishank-aswal-portfolio.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-Visit-blue?style=flat&logo=vercel" height="30"/>
  </a>
  &nbsp;
  <a href="https://linkedin.com/in/dishankaswal" target="_blank">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" height="30" width="40" />
  </a>
  <a href="https://leetcode.com/u/DishAnK_22/" target="_blank">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/leet-code.svg" height="30" width="40" />
  </a>
  <a href="https://codeforces.com/profile/dishank_cf" target="_blank">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/codeforces.svg" height="30" width="40" />
  </a>
</p>
