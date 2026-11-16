<h1 align="center">Hi, I'm Răzvan 👋</h1>

<p align="center">
  <b>Junior Software Engineer</b> · Computer Engineering student at <b>University Politehnica of Bucharest</b><br>
  📍 Bucharest, Romania
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/borca-razvan-andrei/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:razvanborca592@yahoo.com"><img src="https://img.shields.io/badge/Email-6001D2?style=for-the-badge&logo=yahoo&logoColor=white" alt="Email"></a>
  <a href="https://www.borcarazvan.tech/"><img src="https://img.shields.io/badge/Portfolio-borcarazvan.tech-6C63FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
</p>

---

I build software end to end—from secure, concurrent REST APIs in Java to async Rust firmware running on microcontrollers. My core focus is **backend engineering, databases, and embedded systems**, and I'm currently looking for a **Junior Software Engineer** role.

## 🚀 Featured projects

### [Inventory Manager](https://github.com/RazvanAndrei2005/inventory-manager)
`Java 23` `Spring Boot` `Spring Security` `JWT` `JPA` `Swagger`

A secured Spring Boot REST API with **21 endpoints across 4 resources** (auth, users, categories, products).
- Stateless **JWT authentication** with 3 role levels: Admin, Manager, User
- Product search on **7 filter parameters** with pagination and sorting via JPA Specifications, with N+1 queries prevented using `@EntityGraph`
- **Optimistic locking** (`@Version`) and `@Transactional` services to prevent concurrent stock overwrites
- Business rules (duplicate SKUs, 409 conflicts, role changes, JWT expiry) covered by unit tests with **JUnit 5, Mockito and AssertJ**

### [Smart Pet Feeder](https://github.com/RazvanAndrei2005/Smart-Pet-Feeder)
`Embedded Rust` `Embassy` `Raspberry Pi Pico 2 W`

A Wi-Fi-enabled automatic pet feeder with remote web control, built with async Rust.
- **8 peripherals** integrated over I2C, SPI, PWM and GPIO around a Pico 2 W state manager
- Scheduled, **weight-verified portions**: RTC schedule + load-cell feedback + servo dispensing
- PIR pet-presence detection, push-button input, color display with LED/buzzer status, and microSD event logging

### 🔨 Event Discovery Platform *(in development)*
`Full-stack` `Web` `Mobile`

A single full-stack application delivering **real-time event alerts** and a synchronized experience across web and mobile.

<details>
<summary><b>More projects</b></summary>

- **Veterinary Clinic Database** (SQL): relational schema centralizing patient records and appointment scheduling
- **2D Java Platformer**: custom physics, precise collision detection and progressively harder levels
- **Bash/MySQL authentication system**

</details>

## 🛠️ Tech stack

**Languages**<br>
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**Backend**<br>
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

**Testing**<br>
![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge)
![AssertJ](https://img.shields.io/badge/AssertJ-25A162?style=for-the-badge)

**Databases**<br>
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![H2](https://img.shields.io/badge/H2-1021FF?style=for-the-badge)

**Tools, Platforms & Embedded**<br>
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Embassy](https://img.shields.io/badge/Embassy_(Rust)-000000?style=for-the-badge&logo=rust&logoColor=white)
![ARM Cortex-M](https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=for-the-badge&logo=arm&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)

## 🎓 Education & certifications

**B.Sc. Computer Engineering**, University Politehnica of Bucharest (2024 – present), GPA 9.38/10

- Microsoft Azure Fundamentals
- Backend Developer Bootcamp: CodersLab & Trendyol Tech
- NVIDIA: RAG Agents, Industrial Inspection, Data Parallelism (Multi-GPU Deep Learning)
- Cambridge English Certificate (C1)

## 🤝 Community

- Active member of **Google Developer Group (GDG Europe)**: workshops and hackathons
- Trainee at the **Roboforges** Robotics Club
- Member of the Faculty of Engineering Students Association

## 📫 Let's connect

[Portfolio](https://www.borcarazvan.tech/) · [LinkedIn](https://www.linkedin.com/in/borca-razvan-andrei/) · [razvanborca592@yahoo.com](mailto:razvanborca592@yahoo.com)
