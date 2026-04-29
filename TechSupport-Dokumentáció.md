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
* **Microsoft Teams:** Folyamatos csapatkommunikáció.
### 3.3 Csapattagok szerepei
* **Frontend:** UI tervezés, React komponens-architektúra.
* **Backend:** API tervezés, adatbázis migrációk.
* **Desktop:** Adminisztrációs kliens, adatszerkesztési funkciók.

## 4. Rendszerfelépítés
A projekt három különálló egységből áll, amelyek REST API-n keresztül kommunikálnak:

* **[Frontend (Web)](https://github.com/Atmerium/TechSupport_Frontend):** A felhasználói felület (Vite + React).
* **[Backend (API)](https://github.com/Atmerium/TechSupport_Backend):** A központi üzleti logika és adatkezelés (NestJS + Prisma).
* **[WPF Admin App](https://github.com/Kende28/TechSupport_AdminApp/releases/tag/v1.0.0):** Asztali alkalmazás az adatok kezeléséhez (C#).

## 5. Telepítési útmutató
### 5.1 Előfeltételek
* Node.js v18+
* .NET SDK a WPF alkalmazáshoz.
* Futó adatbázis szerver (PostgreSQL vagy MySQL).
### 5.2 Lépésről lépésre útmutató
* A TechSupport projekt mindegyik repo-jában megtalálható a hozzájuk tartózó részletes telepítési útmutató.

## 6. Használati útmutató
### 6.1 Felhasználói felület áttekintése
* **Fejléc és navigáció:** A weboldal tetején található állandó menüsor segítségével gyorsan és egyszerűen elérheted a rendszer összes fő oldalát.
* **Témaváltás:** A kényelmesebb felhasználói élmény érdekében a felület támogatja a világos és sötét mód közötti váltást.

### 6.2 Fő funkciók használata
* **Főoldal:** Olvasd el a weboldal célját bemutató üdvözlő szöveget, amely rövid tájékoztatást nyújt a Lexikon és a Gépösszeállítás funkcióiról, valamint a visszajelzések fontosságáról.
* **Bejelentkezés és Regisztráció:** Hozz létre saját fiókot vagy lépj be a meglévőbe, hogy elmenthesd a számítógép-konfigurációidat és interakcióba léphess a közösséggel.
* **Lexikon:** Böngéssz az alkatrészek között, vagy használj kulcsszavas keresést.
* **Részletek (Márka információk) oldal:** A Lexikonból egy alkatrészre kattintva ezen az oldalon olvashatsz az adott kategóriához tartozó gyártókról (pl. Intel, AMD). Az oldal elmagyarázza a márkák elnevezési logikáját (pl. generációk) és a modellszámok utáni jelzések (mint a "K", "F", "X3D" vagy "G") pontos jelentését. A "Vissza a Lexikonhoz" gombbal bármikor könnyedén visszatérhetsz az előző oldalra.
* **Gépösszeállítás és komment oldal:** Ezen a felületen interaktívan választhatsz felhasználási területet (Irodai / Otthoni vagy Gamer), majd ehhez mérten teljesítményszintet (Belépő szint, Középkategória, Prémium / High-End). A gombokra kattintva a rendszer megjeleníti egy ajánlott konfiguráció vázlatos leírását (javasolt CPU, RAM, tárhely, tápegység stb.). A megjelenő kártya alján található "Kommentek megtekintése" gombbal elolvashatod a többiek véleményét, bejelentkezve pedig te is leírhatod a sajátodat az adott vázlatról.
* **Profil:** Módosítsd adataidat, adminisztrátorként pedig kezeld a regisztrált felhasználókat.

## 7. API dokumentáció
* A TechSupport Backend repojában leírtak alapján indítsa el a backend-et és egy böngészőt nyitva írja be az alábbi linket (http://localhost:3000/api)

## 8. Adatbázis dokumentáció
* **Adatbázis modell:** Prisma ORM-el kezelt relációs séma.
* **Kapcsolatok:** Tartalmazza a felhasználókat, alkatrészeket, alkatrész márkákat, összeállított gépeket és a hozzájuk tartozó kommenteket.
* **Adatbázis kapcsolódási modell**
<img width="800" height="650" alt="Képernyőkép 2026-04-27 145542" src="https://github.com/user-attachments/assets/b096b19d-0821-458f-afd6-f05180ab832b" />

## 9. Tesztelés
* **Unit tesztek:** API végpontok ellenőrzése. Az alábbi [linken](https://github.com/Atmerium/TechSupport_Frontend/wiki/TechSupport-Backend-Tesztjei) megtekinthető a részletes tesztelés
* **Manuális teszt:** UI komponensek vizsgálata, sötét mód vizuális ellenőrzése. A részletes manuális tesztelést a frontend-hez az alábbi [linken](https://github.com/Atmerium/TechSupport_Frontend/wiki/TechSupport-Frontend-Teszt) érheted el

## 10. Jövőbeli fejlesztési lehetőségek
* **Funkcionális:** Saját konfigurációk feltöltése; Lexikon, vagy Gépösszeállítás elem helyben történő változtatás/törlése.
* **Nem funkcionális:** Teljesítményoptimalizálás és további nyelvi támogatások.

## 11. Felhasznált források
* [React Dokumentáció](https://react.dev/)
* [NestJS Dokumentáció](https://docs.nestjs.com/)
* [Bootstrap Dokumentáció](https://getbootstrap.com/)