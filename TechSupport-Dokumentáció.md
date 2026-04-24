# TechSupport projekt

<div align="center">
  <img width="250" height="250" alt="Logo" src="https://github.com/user-attachments/assets/5d268a39-8ece-4184-a64b-140b19c85703"/>
  
  **Interaktív útmutató a számítógépek világához**
</div>

## 1. Bevezetés
### 1.1 A projekt célja
A projekt célja egy olyan interaktív felület létrehozása, amely segítséget nyújt a számítógépes alkatrészek megismerésében, funkcióik megértésében és az építés folyamatában.
* **A célközönség:** Informatikával ismerkedő laikusok, diákok és szakemberek.
* **A projekt hatóköre:** Webes információs felület (Lexikon), interaktív gépösszeállító segédlet és asztali adminisztrációs alkalmazás.

## 2. Specifikáció
### 2.1 Technológiák és függőségek
* **Frontend:** Vite, React, TypeScript, Bootstrap 5.
* **Backend:** NestJS, Prisma ORM, PostgreSQL/MySQL.
* **Adminisztráció:** C#, WPF (.NET).

### 2.2 A projekt céljai
* **Funkcionális követelmények:** * Hardver lexikon kereső funkcióval.
    * Interaktív konfigurátor (kategória és teljesítmény alapú szűrés).
    * Felhasználói profil kezelése és hozzászólási lehetőség.
    * Adminisztrátori panel a jogosultságok és adatok kezeléséhez.
* **Nem funkcionális követelmények:** * Reszponzív, mobilbarát kialakítás.
    * Dinamikus sötét/világos mód támogatása.
    * Biztonságos JWT alapú hitelesítés.

## 3. Fejlesztési módszertan
### 3.1 Csapatmunka keretrendszer
A fejlesztés során agilis módszertant alkalmaztunk, moduláris felépítéssel, amely lehetővé tette a frontend, backend és az adminisztrációs felület párhuzamos fejlesztését.
### 3.2 Támogató eszközök és módszerek
* **GitHub:** Verziókezelés és központi kódtárolás.
* **Discord:** Folyamatos csapatkommunikáció.
### 3.3 Csapattagok szerepei
* **Frontend:** UI tervezés, React komponens-architektúra, állapotkezelés.
* **Backend:** API tervezés, adatbázis migrációk, üzleti logika.
* **Desktop:** Adminisztrációs kliens, adatszerkesztési funkciók.

## 4. Rendszerfelépítés
A projekt három különálló egységből áll, amelyek REST API-n keresztül kommunikálnak:

* **[Frontend (Web)](https://github.com/Atmerium/TechSupport_Frontend):** A felhasználói felület (Vite + React).
* **[Backend (API)](https://github.com/Atmerium/TechSupport_Backend):** A központi üzleti logika és adatkezelés (NestJS + Prisma).
* **[WPF Admin App](https://github.com/Kende28/TechSupport_AdminApp):** Asztali alkalmazás az adatok kezeléséhez (C#).

## 5. Telepítési útmutató
### 5.1 Előfeltételek
* Node.js v18+
* .NET SDK a WPF alkalmazáshoz.
* Futó adatbázis szerver (PostgreSQL vagy MySQL).
### 5.2 Lépésről lépésre útmutató
1. Klónozd a kívánt repozitóriumot.
2. Telepítsd a függőségeket a webes moduloknál: `npm install`.
3. Állítsd be a környezeti változókat (pl. `.env` fájlban az adatbázis elérést).
4. Indítsd el a fejlesztői környezetet: `npm run dev` (Frontend/Backend).

## 6. Használati útmutató
### 6.1 Felhasználói felület áttekintése
Az alkalmazás kártya alapú elrendezést használ, ahol az alkatrészek képekkel és leírásokkal jelennek meg. A téma (sötét/világos) a fejlécben váltható.
### 6.2 Fő funkciók használata
* **Lexikon:** Böngéssz az alkatrészek között, vagy használj kulcsszavas keresést.
* **Gépépítés:** Válaszd ki a felhasználási területet (Irodai/Gamer), majd finomítsd a választást a teljesítményszintekkel.
* **Profil:** Módosítsd adataidat, adminisztrátorként pedig kezeld a regisztrált felhasználókat.

## 7. API dokumentáció
### 7.1 Végpontok és metódusok
* `GET /users`: Felhasználók listázása (Admin).
* `PATCH /users/:id`: Adatok vagy szerepkörök (user/admin) módosítása.
* `DELETE /users/:id`: Felhasználói fiók törlése.
* `GET /parts`: Hardverek adatainak lekérése.

## 8. Adatbázis dokumentáció
* **Adatbázis modell:** Prisma ORM-el kezelt relációs séma.
* **Kapcsolatok:** Tartalmazza a felhasználókat, kategóriákat, alkatrészeket és a hozzájuk tartozó kommenteket.

## 9. Tesztelés
* **Unit tesztek:** Kritikus üzleti logikák és API végpontok ellenőrzése.
* **Manuális teszt:** UI komponensek vizsgálata különböző böngészőkben, sötét mód vizuális ellenőrzése.

## 10. Jövőbeli fejlesztési lehetőségek
* **Funkcionális:** Mentett konfigurációk letöltése PDF formátumban.
* **Nem funkcionális:** Teljesítményoptimalizálás és további nyelvi támogatások.

## 11. Felhasznált források
* [React Dokumentáció](https://react.dev/)
* [NestJS Dokumentáció](https://docs.nestjs.com/)
* [Bootstrap Dokumentáció](https://getbootstrap.com/)