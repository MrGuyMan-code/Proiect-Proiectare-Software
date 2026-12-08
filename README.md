# Sistem Bancar – Aplicație pentru evidența și gestionarea operațiunilor clienților

Acest proiect a fost realizat în cadrul disciplinei **Proiectare Software** și reprezintă un prototip funcțional de sistem bancar. Scopul este de a demonstra înțelegerea arhitecturii unei aplicații reale, cu accent pe **proiectarea bazei de date**, **securitate** și **operațiuni bancare corecte** (partida dublă, tranzacții ACID).

## Codul aplicatiei propriu zise il gasiti la:
https://github.com/MrGuyMan-code/aplicatie_gestiune_conturi_bancare.git

## 🚀 Tehnologii folosite

- **Baza de date:** MySQL 8.0 (InnoDB, ACID)
- **Backend:** Java 17, Spring Boot 4, Spring Security, JWT, Hibernate/JPA
- **Frontend:** Flutter (aplicație client + aplicație ATM separată)
- **Rapoarte PDF:** OpenPDF
- **Configurare:** fișier `application.properties` cu variabile de mediu pentru conexiunea la baza de date

## 📌 Funcționalități principale

- Autentificare cu email/parolă, token JWT, blocare cont după 3 încercări eșuate.
- Roluri (`CLIENT`, `ADMIN`) – rapoartele sunt accesibile doar adminului.
- Transferuri între conturi (aceeași monedă, fonduri suficiente, idempotență).
- Depuneri și retrageri numerar prin conturi interne (Casierie, ATM).
- Extras de cont PDF cu sold inițial, tranzacții și sold final (optimizat cu snapshot-uri).
- Vizualizare tranzacții cu paginare.
- 22 de rapoarte SQL (agregări, JOIN-uri, subquery-uri) pentru admin.

## 🗂️ Structura proiectului
proiect-bd/
├── app/ # Backend Spring Boot
├── db/ # Scripturi SQL (schema, seed, nuke)
├── docs/ # Documentație, diagrame
├── frontend/ # Aplicația Flutter pentru clienți
└── atm/ # Aplicația Flutter pentru ATM


## 🛠️ Rulare

1. **Baza de date:** rulează scripturile din `db/schema` și `db/seed`.
2. **Backend:** `./gradlew build` apoi `java -jar build/libs/app-0.0.1-SNAPSHOT.jar` (sau din IDE). Conexiunea la baza de date poate fi suprascrisă prin variabilele de mediu `DB_URL`, `DB_USER`, `DB_PASS`.
3. **Frontend:** `flutter run` în folderul `frontend` (sau `atm` pentru ATM).

## 👨‍🎓 Autor

Disciplina: Proiectare Software  
An universitar: 2026–2027