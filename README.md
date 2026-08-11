# Jesús David Ramírez Celis

**Systems Engineer · Backend Developer**
Universidad Industrial de Santander · Bucaramanga, Colombia

Systems Engineer specialized in backend development with Java and Spring Boot,
with experience in modular architectures, microservices, hexagonal architecture
and DDD Lite, applying SOLID principles and Clean Code. Experience in software
reengineering over legacy systems in production: reverse engineering,
restructuring, centralized access control verified against OWASP ASVS, and
performance and memory optimization backed by measurement. I work with Spring Boot
on the backend and React, TypeScript or Astro on the frontend, with PostgreSQL,
MySQL and Supabase for data, containerization with Docker and CI/CD through GitHub
Actions. I apply the complete software development life cycle: requirements
analysis, UML diagramming, SCRUM with Jira, automated testing (load, end-to-end
and memory profiling), and cloud deployment.

## 🌐 Socials

[![Email](https://img.shields.io/badge/Email-davidramcel1408%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:davidramcel1408@gmail.com)

---

## 💼 Featured Work

### Reengineering of the COMA platform — Undergraduate thesis
Institutional web platform of Universidad Industrial de Santander, **running in
production**. Java with JSP and Servlets on Tomcat 9, MySQL, 3,700+ commits and
40+ contributors.

The system loaded the full menu tree into every user session and resolved access
control file by file. I redesigned storage into centralized in-memory managers and
moved all authorization into a single servlet filter with deny-by-default.

| Metric | Before | After |
|---|---|---|
| Total heap | 1.40 GB | **69 MB** — 95.2% less |
| Memory per session | 289.59 KB | **12.45 KB** — 95.7% less |
| Live objects | 47.4 M | **1.1 M** |
| Authentication latency | server crashed under load | **16–28 ms** |

Also fixed the database connection pool exhaustion that brought the server down
under moderate load, and verified the new access control against **OWASP ASVS**.

**Tooling built and left to the research group:**
- **SISIFO** — Performance and memory testing environment. Deploys the platform
  and its database in isolated Docker containers, one pair per repository branch,
  and compares two versions under identical load across seven concurrency levels.
- **cachama** — Builds the dependency graph between platform services. Beyond the
  inventory, it surfaced dead services that were never retired.
- **coma-tests** — Automated end-to-end test suite covering the platform's main
  flows, including verification that access control does not break legitimate use.

### MegaCerámica — Production web application
[megaceramica.co](https://megaceramica.co) · Astro 5 · Supabase · Cloudinary · Vercel

Catalog and admin panel built for a real client. Hybrid architecture: static
public catalog for maximum performance, SSR admin panel. Includes a selective
publishing flow that diffs working tables against public tables, and an automatic
product image generator built with Sharp.

### CALUMET Research Group — Legacy system development
Active member resolving issues on the COMA platform within a 40+ person team:
issue-driven workflow, branch per incident, pull requests and code review. Fixed
an XSS vulnerability, duplicate records in the public search engines, and the
login routine.

---

## 🛠️ Tech Stack

**Backend** Java · Spring Boot · JSP & Servlets · Hexagonal Architecture · DDD Lite · SOLID
**Frontend** TypeScript · JavaScript · React · Astro · Tailwind CSS
**Data** PostgreSQL · MySQL · Supabase
**DevOps** Docker · GitHub Actions · Vercel · Tomcat · Ant
**Quality** Load testing · End-to-end testing · Memory profiling (Eclipse MAT) · OWASP ASVS
**Process** SCRUM with Jira · UML · Git · Clean Code

---

# 📊 GitHub Stats

![](https://github-readme-stats.vercel.app/api?username=Subbar26&theme=graywhite&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=Subbar26&theme=graywhite&hide_border=false&include_all_commits=true&count_private=true&layout=compact)
