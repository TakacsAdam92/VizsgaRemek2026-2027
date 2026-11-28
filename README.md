# VizsgaRemek2026-2027

Társam: Mohos Lajos


# 🌿 ZenMassage – Terápiás Kezeléstervező és Időpontfoglaló Rendszer

![Node.js](https://img.shields.io/badge/Node.js-v18+-339933?style=flat&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-REST_API-000000?style=flat&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-10_Táblás_DB-4479A1?style=flat&logo=mysql&logoColor=white)

## 📖 Projekt Áttekintés

A **ZenMassage** egy komplex, webes gyógymasszázs-, rehabilitációs folyamatkövető és online időpontfoglaló rendszer. Az alkalmazás két fő igényt szolgál ki: egyrészt gyors, átlátható, reszponzív online foglalási felületet biztosít a vendégek számára, másrészt lehetővé teszi a terapeuták számára többalkalmas **terápiás kezelési tervek (beutalók/kúrák)** rögzítését, **automatizált heti sorozatfoglalások** generálását és a páciensek előrehaladásának nyomon követését.

---

## 🛠️ Felhasznált Technológiák

| Terület | Technológia | Szerepe a projektben |
| :--- | :--- | :--- |
| **Frontend** | React, Vite, CSS3 | Reszponzív, asztali és mobil eszközökre optimalizált felhasználói és admin felület |
| **Backend** | Node.js, Express.js | RESTful API végpontok, ütközésvizsgálat és sorozatfoglalási üzleti logika |
| **Adatbázis** | MySQL / MariaDB | 10 táblás, 3. normálformára tervezett relációs adatbázis (`zen_massage`) |
| **Biztonság & Kommunikáció** | bcrypt, Nodemailer | Jelszavak titkosítása és automatikus e-mail értesítések küldése |
| **Tesztelés** | Jest / Postman / Selenium | Automatizált API és felhasználói felületi tesztek |

---

## 🗄️ Adatbázis Architektúra (10 tábla)

A `zen_massage` adatbázis az alábbi 10 összekapcsolt táblából áll:

1. **`roles`** – Jogosultsági szintek (*admin, masszőr/terapeuta, vendég*).
2. **`users`** – Felhasználói és terapeuta fiókok adatai.
3. **`service_categories`** – Szolgáltatások kategóriái (*Terápiás gyógymasszázsok, Frissítő részmasszázsok*).
4. **`services`** – Konkrét masszázskezelések időtartammal (perc) és árral (Ft).
5. **`user_services`** – Kapcsolótábla ($N:M$), amely rögzíti, melyik terapeuta milyen kezeléseket végezhet.
6. **`therapies`** – Pácienseknek felírt terápiás kúrák/beutalók (diagnózis, előírt és teljesített alkalmak száma, státusz).
7. **`recurring_series`** – Automatikus sorozatfoglalások ismétlődési szabályai (választott nap, idősáv, alkalomszám).
8. **`blocks`** – Terapeutánként kezelhető kizárt időszakok (szabadságok, ebédszünetek, munkaszüneti napok).
9. **`appointments`** – Konkrét időpontfoglalások (alkalmi és terápiás foglalások, kezelési jegyzetekkel).
10. **`reviews`** – Lezajlott kezelésekhez tartozó csillagos (1–5) és szöveges vendégértékelések.

---

## ✨ Főbb Funkciók

### 👤 Vendég / Páciens oldal
* **Szolgáltatások böngészése:** Masszázstípusok megtekintése kategóriák, időtartam és ár alapján.
* **Többmasszőrös időpontfoglalás:** Masszőr és szabad idősáv választása. A rendszer automatikusan megakadályozza a dupla foglalásokat ugyanarra a masszőrre, miközben más masszőrökhöz engedélyezi az azonos időpontot.
* **E-mail értesítés és lemondás:** Automatikus visszaigazoló e-mail a foglalásról, valamint online időpont-lemondási lehetőség.
* **Értékelések:** Teljesített kezelések értékelése 1–5 csillaggal és szöveges véleménnyel.

### 🔐 Terapeuta / Admin felület (Dashboard)
* **Admin naptár és foglaláskezelés:** Beérkező foglalások áttekintése, státuszok frissítése (*confirmed, completed, cancelled*), kezelési jegyzetek rögzítése.
* **Terápiás kezelési tervek (Beutalók):** Diagnózis és javasolt alkalomszám rögzítése; a rendszer automatikusan számolja a teljesített alkalmakat és lezárja a kúrát a végén.
* **Automatikus sorozatfoglalás:** Egy terápiás kúrához heti lépésközzel (+7 nap) előre legenerálható a teljes foglalássorozat, beépített ütközés- és szabadságvizsgálattal (`blocks`).
* **Kizárt időszakok (`blocks`) és Szolgáltatások (CRUD):** Szabadságok/szünetek felvétele, új masszázsok és kategóriák hozzáadása, árak módosítása.

---

## 📁 Projekt Mappastruktúra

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
