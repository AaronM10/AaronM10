<p align="center">
  <img src="./assets/banner.svg" alt="Aaron Mojica, Software Engineer, Computer Science at the University of Sheffield" width="100%">
</p>

<p align="center">
  <b>Final-year Computer Science student looking for a graduate software engineering role.</b><br>
  I build back-end services and deploy them with Docker, Kubernetes and Jenkins,<br>
  and I've delivered a procurement system for a real client, the University of Sheffield.
</p>

<br>

<h2 align="center">📌 Featured work</h2>

<p align="center"><i>Click a project name to see the code</i></p>

### [Procurement & Lifecycle Management](https://github.com/AaronM10/procurement-lifecycle-management)
**Team project for a real client: the University of Sheffield procurement team**

- Tracks a purchase from the first request, through triage and risk tiering, to a signed vendor contract
- Four user roles, each with its own dashboard and permissions, plus university single sign-on
- KPI reports on turnaround times, automatic emails, and browser-tested features

`Ruby on Rails` &nbsp; `PostgreSQL` &nbsp; `RSpec` &nbsp; `Capybara` &nbsp; `Capistrano`

<br>

### [URL Shortener](https://github.com/AaronM10/URL_shortener)
**A Spring Boot service, containerised and running on Kubernetes**

- REST API that turns long links into short codes, stored in PostgreSQL
- Multi-stage Docker build, deployed to Kubernetes with the database on its own persistent storage
- Jenkins pipeline that builds, tests and pushes the image

`Java` &nbsp; `Spring Boot` &nbsp; `PostgreSQL` &nbsp; `Docker` &nbsp; `Kubernetes` &nbsp; `Jenkins`

<br>

### [Freelancer & Commissioner Platform](https://github.com/AaronM10/Freelancer-And-Commissioner-Project)
**My A-level project: a marketplace connecting freelancers with people who need work done**

- Two-factor login with codes sent by email, plus password reset
- Full order workflow: request, accept or decline, complete or cancel
- Milestones and challenges that reward freelancers for progress

`Python` &nbsp; `CustomTkinter` &nbsp; `MySQL`

<br>

### [Kubernetes & Docker Lab](https://github.com/AaronM10/Learning_K8s_Docker)
**Where I learned Kubernetes before using it in the URL shortener**

- A web app running as three replicas, with MongoDB, ConfigMaps and Secrets
- NGINX Ingress for routing, and the whole setup runs from one script or Jenkins

`Kubernetes` &nbsp; `Docker` &nbsp; `MongoDB` &nbsp; `Jenkins`

<br>

<h2 align="center">🛠️ Skills</h2>

<p align="center">
  <img width="100%" src="./assets/skills-3.svg" alt="Skill levels out of 10. Languages: Python 8, SQL 7, C# 6, Java 6. Frameworks: Spring Boot 6, Ruby on Rails 6, Blazor/.NET 5. DevOps and cloud: Docker 6, Kubernetes 5, AWS 5, Jenkins 4. Testing: RSpec 6, JUnit 4. Tools: Git 7.">
</p>

<br>

<h2 align="center">🧭 Journey</h2>

<p align="center">
  <img src="./assets/journey-4.svg" alt="Journey: 2020 started programming (C#, OOP basics); 2021 first API (C#, Blazor, .NET); 2022–2024 Freelancer &amp; Commissioner Platform (A-level project, Python, MySQL); 2025 ClimbingApp (Python, AWS); 2025 Procurement &amp; Lifecycle Management (Rails, real client); 2026 Kubernetes &amp; Docker Lab; 2026 URL Shortener (Spring Boot, Kubernetes, Jenkins); 2027 graduate, BSc Computer Science">
</p>

<br>

<h2 align="center">🌱 Now</h2>

**URL Shortener: turning it into a set of microservices**<br>
Right now the service can create short codes. Next I'm adding the redirect endpoint (`GET /{code}`) so short links actually take you somewhere, counting clicks on each link, and validating the URLs people submit. After that I'm splitting user accounts into their own service, so links can belong to users, and adding a deploy stage to the Jenkins pipeline so every change goes straight onto Kubernetes.

**Dissertation: does more varied testing find bugs faster?**<br>
I'm comparing Adaptive Random Testing, in particular Fixed-Size-Candidate-Set ART (FSCS-ART), with plain random testing. ART spreads test inputs out across the input space instead of picking them blindly. I'm measuring how quickly each approach finds faults and whether the extra work of choosing diverse inputs is worth it, and I'm also looking at how search-based test generation fits in.

**Applying for graduate software engineering roles** starting in 2027.
