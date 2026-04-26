# Feljegyzett tesztek a TechSupport Frontend-jéhez

# Projekt Tesztelési Napló

Ez a táblázat a rendszer funkcionális tesztjeinek aktuális állapotát mutatja be.

| Teszt ID | Funkció / Lépés | Várt eredmény | Tényleges eredmény | Státusz |
| :--- | :--- | :--- | :--- | :---: |
| **NAV-01** | Navigáció a Főoldalra | Visszairányítás a kezdőoldalra. | Sikeresen megtörtént. | ✅ |
| **NAV-02** | Navigáció a Lexikonra | Lexikon aloldal betöltése. | Rendszer betöltötte. | ✅ |
| **NAV-03** | Navigáció a Gépösszeállítóra | Interaktív felület megjelenése. | Oldal megjelent. | ✅ |
| **NAV-04** | Navigáció a Bejelentkezésre | Bejelentkezési űrlap megjelenése. | Átirányítás sikeres. | ✅ |
| **NAV-05** | Kijelentkezés gomb | Munkamenet lezárása. | Felhasználó kiléptetve. | ✅ |
| **LNK-01** | Készítők GitHub linkjei | Megfelelő profilok betöltése. | Linkek működnek. | ✅ |
| **LNK-02** | Footer GitHub link | Forráskód repozitórium megnyitása. | Átirányítás sikeres. | ✅ |
| **LEX-01** | Alkatrész kártya kattintás | Részletes tulajdonságok listázása. | Adatok megjelentek. | ✅ |
| **LEX-02** | Keresés (szöveg) | Dinamikus szűrés a listában. | Szűrő működik. | ✅ |
| **LEX-03** | Keresés (szám) | Nincs találat (ha nem releváns). | Lista üres maradt. | ✅ |
| **GB-01** | Irodai/Otthoni gomb | Kategóriák megjelenítése. | Sikeres megjelenítés. | ✅ |
| **GB-02** | Gamer gomb | Kategóriák megjelenítése. | Sikeres megjelenítés. | ✅ |
| **GB-03** | Irodai -> Belépő szint | Megfelelő gépösszeállítás betöltése. | Összeállítás megjelent. | ✅ |
| **GB-04** | Irodai -> Középkategória | Megfelelő gépösszeállítás betöltése. | Összeállítás megjelent. | ✅ |
| **GB-05** | Irodai -> Prémium | Megfelelő gépösszeállítás betöltése. | Összeállítás megjelent. | ✅ |
| **GB-06** | Gamer -> Belépő szint | Megfelelő gépösszeállítás betöltése. | Összeállítás megjelent. | ✅ |
| **GB-07** | Gamer -> Középkategória | Megfelelő gépösszeállítás betöltése. | Összeállítás megjelent. | ✅ |
| **GB-08** | Gamer -> Prémium | Megfelelő gépösszeállítás betöltése. | Összeállítás megjelent. | ✅ |
| **GB-09** | Kommentek megtekintése | Átnavigálás a komment szekcióhoz. | Navigáció sikeres. | ✅ |
| **GB-10** | Kommentek (vendég) | Csak megtekintési jogosultság. | Funkció tesztelve. | ✅ |
| **GB-11** | Kommentek (bejelentkezett) | Írási jogosultság megléte. | Funkció tesztelve. | ✅ |
| **GB-12** | Jelentkezz be gomb | Átirányítás a Login oldalra. | Sikeres átirányítás. | ✅ |
| **GB-13** | Komment beküldése | Üzenet rögzítése és megjelenítése. | Komment megjelent. | ✅ |
| **LG-01** | Belépés (helyes adatok) | Sikeres autentikáció. | Belépés történt. | ✅ |
| **LG-02** | Rossz e-mail/felhasználónév | Hozzáférés elutasítva, hibaüzenet. | Hibaüzenet megjelent. | ✅ |
| **LG-03** | Rossz jelszó | Hozzáférés elutasítva, hibaüzenet. | Hibaüzenet megjelent. | ✅ |
| **LG-04** | Regisztrációs link | Regisztrációs felület betöltése. | Oldal betöltve. | ✅ |
| **LG-05** | Helyes regisztráció | Új fiók sikeres létrehozása. | Regisztráció sikeres. | ✅ |
| **LG-06** | Foglalt felhasználónév | Figyelmeztetés küldése. | Hibaüzenet megjelent. | ✅ |
| **LG-07** | Foglalt e-mail cím | Figyelmeztetés küldése. | Hibaüzenet megjelent. | ✅ |
| **LG-08** | Hibás e-mail formátum | Validációs hiba jelzése. | Hibaüzenet megjelent. | ✅ |
| **LG-09** | Eltérő jelszavak | Validációs hiba jelzése. | Hibaüzenet megjelent. | ✅ |
| **PR-01** | Admin bejelentkezés | Admin funkciók aktiválása. | Panel elérhető. | ✅ |
| **PR-02** | User bejelentkezés | Admin funkciók elrejtése. | Hozzáférés tiltva. | ✅ |
| **PR-03** | Név módosítása | Adatbázis frissítése. | Módosítás mentve. | ✅ |
| **PR-04** | E-mail módosítása | Adatbázis frissítése. | Módosítás mentve. | ✅ |
| **PR-05** | Üres név mentése | Mentés megakadályozása. | Sikertelen mentés. | ✅ |
| **PR-06** | Üres e-mail mentése | Mentés megakadályozása. | Sikertelen mentés. | ✅ |
| **PR-07** | Név módosítás elvetése | Eredeti adat megtartása. | Változás elvetve. | ✅ |
| **PR-08** | E-mail módosítás elvetése | Eredeti adat megtartása. | Változás elvetve. | ✅ |
| **PR-09** | Admin jog adása (User 1) | Jogosultsági szint emelése. | Sikeres módosítás. | ✅ |
| **PR-10** | Admin jog adása (User 2) | Jogosultsági szint emelése. | Sikeres módosítás. | ✅ |
| **PR-11** | Admin jog adása (User 3) | Jogosultsági szint emelése. | Sikeres módosítás. | ✅ |
| **PR-12** | Felhasználó törlése | Adatok végleges eltávolítása. | Törlés sikeres. | ✅ |
| **TH-01** | Téma váltása | Sötét/Világos mód aktiválása. | Vizuális váltás kész. | ✅ |