# VizsgaRemek2026-2027

# 🌿 ZenMassage – Terápiás Kezeléstervező és Időpontfoglaló Rendszer

![Node.js](https://img.shields.io/badge/Node.js-v18+-339933?style=flat&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-REST_API-000000?style=flat&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-10_Táblás_DB-4479A1?style=flat&logo=mysql&logoColor=white)

<p align="center">
  <a href="#attekintes">Áttekintés</a> •
  <a href="#technologiak">Technológiák</a> •
  <a href="#menurendszer">Menürendszer</a> •
  <a href="#er-modell">Interaktív ER-Modell</a> •
  <a href="#adattablak">Adattáblák</a> •
  <a href="#telepites">Telepítés</a> •
  <a href="#teszt-fiokok">Teszt fiókok</a>
</p>

---

## 📑 Tartalomjegyzék

1. [Projekt Áttekintés](#attekintes)
2. [Felhasznált Technológiák](#technologiak)
3. [Főbb Funkciók és Üzleti Logika](#funkciok)
4. [Az Alkalmazás Menürendszere](#menurendszer)
5. [Interaktív ER-Modell (Egyed-Kapcsolat Diagram)](#er-modell)
6. [Adattáblák Felsorolása (10 tábla)](#adattablak)
7. [Projekt Mappastruktúra](#mappastruktura)
8. [Telepítési és Futtatási Útmutató](#telepites)
9. [Teszt Belépési Adatok](#teszt-fiokok)
10. [Készítették](#keszitettek)

---

<a id="attekintes"></a>
## 📖 1. Projekt Áttekintés

A **ZenMassage** egy komplex, webes gyógymasszázs-, rehabilitációs folyamatkövető és online időpontfoglaló rendszer. Az alkalmazás két fő igényt szolgál ki: egyrészt gyors, átlátható, asztali és mobil eszközökön is kényelmesen használható foglalási felületet biztosít a vendégek számára, másrészt lehetővé teszi a terapeuták számára többalkalmas **terápiás kezelési tervek (beutalók/kúrák)** rögzítését, **automatizált heti sorozatfoglalások** generálását és a páciensek előrehaladásának nyomon követését.

---

<a id="technologiak"></a>
## 🛠️ 2. Felhasznált Technológiák

| Terület | Technológia | Szerepe a projektben |
| :--- | :--- | :--- |
| **Frontend** | React, Vite, CSS3 | Reszponzív, asztali és mobil eszközökre optimalizált felhasználói és admin felület |
| **Backend** | Node.js, Express.js | RESTful API végpontok, ütközésvizsgálat és sorozatfoglalási üzleti logika |
| **Adatbázis** | MySQL / MariaDB | 10 táblás, 3. normálformára tervezett relációs adatbázis (`zen_massage`) |
| **Biztonság & Kommunikáció** | bcrypt, Nodemailer | Jelszavak titkosítása és automatikus e-mail értesítések küldése |
| **Tesztelés** | Jest / Postman / Selenium | Automatizált API és felhasználói felületi tesztek |

---

<a id="funkciok"></a>
## ✨ 3. Főbb Funkciók és Üzleti Logika

* **Többmasszőrös időpontfoglalás és ütközésvédelem:** Két vendég foglalhat azonos időpontra különböző terapeutákhoz, azonban ugyanazon terapeuta esetében a rendszer 3 szinten (Frontend, Backend intervallum-ellenőrzés, Adatbázis) megakadályozza a dupla foglalásokat és a szabadságokra (`blocks`) történő foglalást.
* **Terápiás kezelési tervek (Beutalók / Kúrák):** A terapeuta diagnózist és javasolt alkalomszámot (pl. 6 alkalom gyógymasszázs) rögzíthet a pácienshez. A rendszer automatikusan számolja a teljesített alkalmakat, és a kúra végén lezárja azt.
* **Automatikus sorozatfoglalás:** Egy terápiás kúrához a rendszer heti lépésközzel (+7 nap) előre legenerálja a teljes foglalássorozatot, automatikusan ellenőrizve a jövőbeli ütközéseket és munkaszüneteket.
* **E-mail értesítés, lemondás és értékelés:** Automatikus visszaigazoló e-mail foglaláskor, online lemondási lehetőség, valamint 1–5 csillagos vendégértékelési rendszer a lezajlott kezelések után.

---

<a id="menurendszer"></a>
## 🧭 4. Az Alkalmazás Menürendszere

A rendszer két jól elkülönített navigációs menüvel rendelkezik a felhasználói szerepkörnek megfelelően:

### 👤 Publikus / Vendég Menü (Felső navigációs sáv)
* **Főoldal (`/`)** – A szalon bemutatása, kiemelt szolgáltatások és páciensértékelések.
* **Szolgáltatások (`/services`)** – Masszázstípusok böngészése kategóriák, időtartam és ár szerint.
* **Időpontfoglalás (`/booking`)** – Szolgáltatás, terapeuta és szabad idősáv kiválasztása, foglalás véglegesítése.
* **Galéria (`/gallery`)** – Képek a szalonról és a kezelőhelyiségekről.
* **Időpont lemondása (`/cancel`)** – Korábbi foglalás lemondása az e-mailben kapott azonosító alapján.
* **Bejelentkezés (`/admin`)** – Belépés a terapeuta és adminisztrátori felületre.

### 🔐 Terapeuta / Admin Menü (Vezérlőpult)
* **Naptár és Foglalások** – Napi/heti nézet, foglalások státuszának kezelése (*confirmed, completed, cancelled*) és kezelési jegyzetek írása.
* **Terápiák és Beutalók** – Új kezelési tervek rögzítése, diagnózis és javasolt alkalomszám megadása, előrehaladás követése.
* **Sorozatfoglalás indítása** – Több hetes, ismétlődő időpontok automatikus generálása aktív terápiákhoz.
* **Kizárt időszakok (`Blocks`)** – Szabadságok, ebédszünetek és munkaszüneti napok rögzítése terapeutánként.
* **Szolgáltatások és Kategóriák** – Masszázstípusok, árak és időtartamok létrehozása, módosítása, törlése (CRUD).

---

<a id="er-modell"></a>
## 🕸️ 5. Interaktív ER-Modell (Egyed-Kapcsolat Diagram)

> 💡 *Tipp: A diagram jobb felső sarkában található vezérlőkkel nagyíthatod, kicsinyítheted és mozgathatod az adatmodellt!*

```mermaid
erDiagram
    roles ||--o{ users : "rendelkezik"
    service_categories ||--o{ services : "tartalmaz"
    users ||--o{ user_services : "vegezhet"
    services ||--o{ user_services : "hozzarendelve"
    users ||--o{ therapies : "felir"
    services ||--o{ therapies : "javasolt_kezeles"
    therapies ||--o{ recurring_series : "sorozatot_indit"
    users ||--o{ recurring_series : "terapeuta"
    services ||--o{ recurring_series : "szolgaltatas"
    users ||--o{ blocks : "kizar"
    users ||--o{ appointments : "fogad"
    services ||--o{ appointments : "lefoglalt"
    therapies ||--o{ appointments : "kurahoz_tartozik"
    recurring_series ||--o{ appointments : "resze"
    appointments ||--o| reviews : "ertekeles"

    roles {
        int id PK
        varchar name UK
    }

    users {
        int id PK
        int role_id FK
        varchar username UK
        varchar full_name
        varchar email
        varchar phone
        varchar password_hash
    }

    service_categories {
        int id PK
        varchar name
        text description
    }

    services {
        int id PK
        int category_id FK
        varchar name
        int duration
        int price
    }

    user_services {
        int id PK
        int user_id FK
        int service_id FK
    }

    therapies {
        int id PK
        int therapist_id FK
        int service_id FK
        varchar patient_name
        varchar patient_email
        varchar patient_phone
        text diagnosis
        int recommended_sessions
        int completed_sessions
        varchar status
        datetime created_at
    }

    recurring_series {
        int id PK
        int therapy_id FK
        int user_id FK
        int service_id FK
        int day_of_week
        time preferred_time
        int total_occurrences
        datetime created_at
    }

    blocks {
        int id PK
        int user_id FK
        datetime start_time
        datetime end_time
        varchar reason
    }

    appointments {
        int id PK
        int service_id FK
        int user_id FK
        int therapy_id FK
        int series_id FK
        int session_number
        varchar customer_name
        varchar customer_email
        varchar customer_phone
        datetime start_time
        datetime end_time
        varchar source
        varchar status
        text therapist_notes
    }

    reviews {
        int id PK
        int appointment_id FK
        int rating
        text comment
        datetime created_at
    }
```

---

<a id="adattablak"></a>
## 🗄️ 6. Adattáblák Felsorolása (10 tábla)

A `zen_massage` relációs adatbázis az alábbi 10 összekapcsolt táblából épül fel:

| # | Tábla neve | Szerepe a rendszerben | Főbb kapcsolatok (FK) |
| :--- | :--- | :--- | :--- |
| **1.** | `roles` | Jogosultsági szerepkörök (*admin, masszor, vendeg*) | — |
| **2.** | `users` | Felhasználói, adminisztrátori és terapeuta fiókok | `role_id` → `roles.id` |
| **3.** | `service_categories` | Masszázsszolgáltatások fő kategóriái (*Terápiás, Frissítő*) | — |
| **4.** | `services` | Konkrét masszázskezelések időtartammal (perc) és árral (Ft) | `category_id` → `service_categories.id` |
| **5.** | `user_services` | **Kapcsolótábla ($N:M$):** melyik terapeuta milyen kezelést végezhet | `user_id` → `users.id`, `service_id` → `services.id` |
| **6.** | `therapies` | Terápiás kezelési tervek / beutalók (diagnózis, előírt és teljesített alkalmak) | `therapist_id` → `users.id`, `service_id` → `services.id` |
| **7.** | `recurring_series` | Automatikus heti sorozatfoglalások ismétlődési szabályai | `therapy_id` → `therapies.id`, `user_id` → `users.id`, `service_id` → `services.id` |
| **8.** | `blocks` | Terapeutánként kezelhető kizárt időszakok (szabadságok, szünetek) | `user_id` → `users.id` |
| **9.** | `appointments` | Konkrét időpontfoglalások (alkalmi és terápiás alkalmak, jegyzetekkel) | `service_id` → `services.id`, `user_id` → `users.id`, `therapy_id` → `therapies.id`, `series_id` → `recurring_series.id` |
| **10.** | `reviews` | Lezajlott kezelésekhez tartozó csillagos (1–5) és szöveges értékelések | `appointment_id` → `appointments.id` |

---

<a id="mappastruktura"></a>
## 📁 7. Projekt Mappastruktúra

```text
ZenMassage/
├── backend/                # Node.js + Express REST API
│   ├── config/             # Adatbázis kapcsolat (db.js)
│   ├── controllers/        # Üzleti logika és SQL lekérdezések
│   ├── routes/             # API végpontok definíciói
│   ├── utils/              # E-mail küldő modul (sendEmail.js)
│   └── server.js           # Szerver belépési pont
├── public/                 # Statikus erőforrások
├── src/                    # React + Vite frontend alkalmazás
│   ├── assets/             # Képek, logók
│   ├── components/         # Újrafelhasználható és Admin komponensek
│   ├── pages/              # Oldalak (Home, Booking, Admin, Gallery, Cancel)
│   └── services/           # Frontend API kommunikációs réteg
├── zen_massage.sql         # 10 táblás adatbázis export fájl (dump)
└── package.json            # Frontend függőségek és futtatási szkriptek
```

---

<a id="telepites"></a>
## 🚀 8. Telepítési és Futtatási Útmutató

### 1. Előfeltételek
* **Node.js** (v18.x vagy újabb) és **npm**
* **XAMPP** (Apache + MySQL/MariaDB) vagy önálló **MySQL Server (v8.x+)**
* **Git**

### 2. Repository letöltése
```bash
git clone [https://github.com/FELHASZNALONEV/ZenMassage.git](https://github.com/FELHASZNALONEV/ZenMassage.git)
cd ZenMassage
```

### 3. Adatbázis beállítása
1. Indítsd el a **XAMPP Control Panel**-ben az `Apache` és `MySQL` szolgáltatásokat.
2. Nyisd meg a `http://localhost/phpmyadmin` felületet.
3. Hozz létre egy `zen_massage` nevű adatbázist (`utf8mb4_hungarian_ci` illesztéssel), majd importáld be a gyökérmappában található **`zen_massage.sql`** fájlt.
4. Ellenőrizd az adatbázis-kapcsolati adatokat a `backend/config/db.js` (vagy `backend/.env`) fájlban.

### 4. Backend (API) telepítése és indítása
Nyiss egy terminált a projekt gyökérmappájában:
```bash
cd backend
npm install
npm start
```

### 5. Frontend (React + Vite) telepítése és indítása
Nyiss egy **másik** terminált a projekt gyökérmappájában:
```bash
npm install
npm run dev
```
Ezután nyisd meg a böngészőben a terminál által kiírt címet (alapértelmezetten: **`http://localhost:5173`**).

---

<a id="teszt-fiokok"></a>
## 🔑 9. Teszt Belépési Adatok (Vizsgáztatáshoz)

| Szerepkör | Felhasználónév | Jelszó |
| :--- | :--- | :--- |
| **Admin / Terapeuta** | `admin` | `********` *(Ide írjátok be a tesztjelszót)* |

---

<a id="keszitettek"></a>
## 👥 10. Készítették

* **[Takács Ádám Bence]** – Full-Stack fejlesztés (Frontend, Backend, Adatbázis, Tesztelés & Dokumentáció) 
* **[Mohos Lajos]** – Full-Stack fejlesztés (Frontend, Backend, Adatbázis, Tesztelés & Dokumentáció)

*Készült a 2026/2027-es tanév Szoftverfejlesztő és -tesztelő szakmai vizsgájára.*
