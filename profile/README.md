# Cursuri IEEIA – proiecte practice

Bine ați venit! Aici găsiți proiectele de laborator, construite pas cu pas.
Fiecare proiect are **etape**. La fiecare etapă puteți descărca codul, citi teoria
și partea practică (online sau în Word) și rula testele.

📖 **Toate cursurile, online: [ieeia-cursuri.github.io](https://ieeia-cursuri.github.io)**

## Proiecte

| Curs | Proiect | Ultima etapă publicată | Document Word |
|------|---------|------------------------|---------------|
| Baze de date (curs) | [eStudent DB – Baze de date și limbajul SQL](https://github.com/ieeia-cursuri/eStudent-DataBase-curs) – suport de curs: studenți, grupe, discipline și note, PostgreSQL 18, PL/pgSQL, Node.js + Prisma, cu exerciții rezolvate · 📖 [**citește online**](https://ieeia-cursuri.github.io/eStudent-DataBase-curs/) | [`etapa-22`](https://github.com/ieeia-cursuri/eStudent-DataBase-curs/releases/tag/etapa-22) – Exerciții recapitulative, erori frecvente și glosar | [Releases](https://github.com/ieeia-cursuri/eStudent-DataBase-curs/releases) |
| Aplicații web (curs) | [Aplicația web eStudent](https://github.com/ieeia-cursuri/eStudent-Aplicatie-curs) – suport de curs: aplicația web a bazei eStudent, NestJS, Prisma, React/Vite, PostgreSQL 18, Docker, teste E2E cu Playwright, în 14 capitole · 📖 [**citește online**](https://ieeia-cursuri.github.io/eStudent-Aplicatie-curs/) | [`etapa-14`](https://github.com/ieeia-cursuri/eStudent-Aplicatie-curs/releases/tag/etapa-14) – Securitate și testarea end-to-end | [Releases](https://github.com/ieeia-cursuri/eStudent-Aplicatie-curs/releases) |
| Baze de date | [HealthMonitor DB](https://github.com/ieeia-cursuri/HealthMonitor-DataBase-proiect) – monitorizarea la distanță a pacienților, PostgreSQL 18 · 📖 [**citește online**](https://ieeia-cursuri.github.io/HealthMonitor-DataBase-proiect/) | [`etapa-14`](https://github.com/ieeia-cursuri/HealthMonitor-DataBase-proiect/releases/tag/etapa-14) – Predarea proiectului | [Releases](https://github.com/ieeia-cursuri/HealthMonitor-DataBase-proiect/releases) |
| Aplicații web | [Aplicația web HealthMonitor](https://github.com/ieeia-cursuri/HealthMonitor-Aplicatie-proiect) – interfața web a bazei HealthMonitor: NestJS, Prisma, React, WebSocket, Docker · 📖 [**citește online**](https://ieeia-cursuri.github.io/HealthMonitor-Aplicatie-proiect/) | [`etapa-14`](https://github.com/ieeia-cursuri/HealthMonitor-Aplicatie-proiect/releases/tag/etapa-14) – Predarea proiectului | [Releases](https://github.com/ieeia-cursuri/HealthMonitor-Aplicatie-proiect/releases) |
| Baze de date | [eLibrary DB](https://github.com/ieeia-cursuri/eLibrary-DataBase-proiect) – baza de date BIBLIOTECA, Oracle 21c XE, SQL și PL/SQL · 📖 [**citește online**](https://ieeia-cursuri.github.io/eLibrary-DataBase-proiect/) | [`etapa-13`](https://github.com/ieeia-cursuri/eLibrary-DataBase-proiect/releases/tag/etapa-13) – Probleme de sinteză | [Releases](https://github.com/ieeia-cursuri/eLibrary-DataBase-proiect/releases) |
| Aplicații desktop | [Aplicația desktop eLibrary](https://github.com/ieeia-cursuri/eLibrary-Aplicatie-proiect) – aplicația bibliotecii în C# Windows Forms, cu Oracle (ODP.NET) · 📖 [**citește online**](https://ieeia-cursuri.github.io/eLibrary-Aplicatie-proiect/) | [`etapa-14`](https://github.com/ieeia-cursuri/eLibrary-Aplicatie-proiect/releases/tag/etapa-14) – Predarea proiectului | [Releases](https://github.com/ieeia-cursuri/eLibrary-Aplicatie-proiect/releases) |

## Cum lucrați cu o etapă

1. Intrați în repo-ul proiectului → **Releases** → alegeți etapa (ex: `etapa-03`).
2. Descărcați **Source code (zip)** și documentul Word atașat.
3. Citiți lecția: `docs/03-....md` (se vede direct pe GitHub), documentul Word sau site-ul cursului (📖 citește online) (cu meniu, căutare și butoanele fiecărei etape).
4. Rulați aplicația și testele cu comenzile din `README.md` al proiectului.
5. Vreți să lucrați singuri? Porniți de la etapa anterioară, implementați etapa,
   apoi verificați cu testele și comparați cu soluția.

Cu git:
```
git clone https://github.com/ieeia-cursuri/HealthMonitor-DataBase-proiect
cd HealthMonitor-DataBase-proiect
git switch -c rezolvarea-mea etapa-02     # porniți de la etapa 2
git diff etapa-02 etapa-03                 # ce s-a schimbat în etapa 3
```
