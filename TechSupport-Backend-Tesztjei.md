# API Végpontok Tesztelési Jegyzőkönyve

| Tábla | Feltétel | Elvárt eredmény | Kapott eredmény | Dátum |
| :--- | :--- | :--- | :--- | :--- |
| **brands** | Autentikáció nélkül márka létrehozása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 9:08 |
| **brands** | Márkák listázása | 200: Márkák kilistázva | 200: Visszaadja a márkákat | 2026. 4. 14. 9:10 |
| **brands** | Márka lekérdezése id alapján | 200: Visszaadja a márkát | 200: Visszaadja a márkákat | 2026. 4. 14. 9:14 |
| **brands** | Márka lekérdezése nem létező id alapján | 404: Márka nem található | 200: Üres | 2026. 4. 14. 9:20 |
| **brands** | Autentikáció nélkül márka módosítása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 10:16 |
| **brands** | Autentikáció nélkül márka törlése | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 10:16 |
| **parts** | Autentikáció nélkül alkatrész létrehozása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 10:18 |
| **parts** | Alkatrészek listázása | 200: Alkatrészek kilistázva | 200: Alkatrészek kilistázva | 2026. 4. 14. 10:21 |
| **parts** | Alkatrészek listázása id alapján | 200: Visszaadja az alkatrészt | 200: Visszaadja az alkatrészt | 2026. 4. 14. 10:23 |
| **parts** | Alaktrész listázása nem létező id alapján | 200: Üres | 200: Üres | 2026. 4. 14. 10:27 |
| **parts** | Autentikáció nélkül alkatrész módosítása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 10:29 |
| **parts** | Authentikáció nélkül alkatrész törlése | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 10:30 |
| **auth/login** | Nem létező felhasználó bejelentkezés | 404: Felhasználó nem található | 403: Invalid email/username, Forbidden | 2026. 4. 14. 10:33 |
| **auth/login** | Üres felhasználónév és jelszó | 400: Hibás felhasználó név vagy jelszó | 400: Bad Request | 2026. 4. 14. 10:33 |
| **auth/me** | Autentikáció nélkül felhasználó adatainak listázása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 10:36 |
| **builds** | Autentikáció nélkül számítógép összeállítása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 11:06 |
| **builds** | Számítógépek listázása | 200: Számítógépek listázva | 200: Számítógépek listázva | 2026. 4. 14. 10:23 |
| **builds** | Számítógép listázása id alapján | 200: Listázza a számítógépet | 200: Listázza a számítógépet | 2026. 4. 14. 11:12 |
| **builds** | Számítógép listázása nem létező id alapján | 200: Üres | 200: Üres | 2026. 4. 14. 11:13 |
| **builds** | Autentikáció nélkül számítógép módosítása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 11:14 |
| **builds** | Autentikáció nélkül számítógép törlése | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 11:15 |
| **comments** | Autentikáció nélkül komment létrehozása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 11:18 |
| **comments** | Kommentek listázása | 200: Kommenteket listázva | 200: Kommentek listázva | 2026. 4. 14. 11:21 |
| **comments** | Komment listázása id alapján | 200: Üres | 200: Üres | 2026. 4. 14. 11:22 |
| **comments** | Autentikáció nélkül komment módosítása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 11:23 |
| **comments** | Autentikáció nélkül komment törlése | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 11:24 |
| **comments** | kommentek listázása buildId alapján | 200: Kommenteket listázva | 200: Kommentek listázva | 2026. 4. 14. 11:25 |
| **users** | Felhasználó létrehozása hibás e-mail-el | 400: Hibás adatok | 400: userEmail must be an email, Bad Request | 2026. 4. 14. 11:29 |
| **users** | Felhasználó létrehozása üres adatokkal | 400: Hibás adatok | 400: Bad Request (Multiple Validation Errors) | 2026. 4. 14. 11:31 |
| **users** | Felhasználó létrehozása | 200: Sikeresen létrehozva | 200: Bejelentkező felhasználó adatai | 2026. 4. 14. 11:34 |
| **users** | Felhasználók listázása | 200: Felhasználók listázva | 200: Felhasználók listázva | 2026. 4. 14. 11:35 |
| **users** | Felhasználó listázása id alapján | 200: Felhasználó listázva | 200: Felhasználó listázva | 2026. 4. 14. 11:37 |
| **users** | Felhasználó listázása nem létező id alapján | 200: Üres | 200: Üres | 2026. 4. 14. 11:38 |
| **users** | Autentikáció nélkül felhasználó módosítása | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 11:39 |
| **users** | Authentikáció nélkül felhasználó törlése | 401: Unauthorized | 401: Unauthorized | 2026. 4. 14. 11:45 |
| **auth/login** | Bejelentkezés létező felhasználóval | 200: Bejelentkezve, token listázása | 201: token, role listázva | 2026. 4. 14. 11:47 |
| **auth/me** | Bejelentkezett felhasználó listázása | 201: Bejelentkezett felhasználó adatai | 200: Bejelentkezett felhasználó adatai | 2026. 4. 14. 11:50 |
| **brands** | Márka létrehozás üres adatokkal (Auth) | 400: Hibásan megadott adatok | 400: Bad Request (Validation failed) | 2026. 4. 14. 11:53 |
| **brands** | Márka létrehozása (Auth) | 200: Márka adatai | 201: Létrehozott márka adatai | 2026. 4. 14. 11:57 |
| **brands** | Márka módosítás üres adatokkal (Auth) | 200: Márka adatai | 400: Bad Request | 2026. 4. 14. 11:59 |
| **brands** | Márka módosítása (Auth) | 200: Márka adatai | 200: Márka adatai | 2026. 4. 14. 12:01 |
| **brands** | Márka törlése (Auth) | 201: Márka sikeresen törölve | 200: Törölt márka adatai | 2026. 4. 14. 12:02 |
| **brands** | Nem létező márka törlése (Auth) | 401: Hibás adatok | 500: Internal server error | 2026. 4. 14. 12:03 |
| **parts** | Alkatrész létrehozás üres adatokkal (Auth) | 400: Bad Request | 400: partName should not be empty | 2026. 4. 14. 12:06 |
| **parts** | Alkatrész létrehozása (Auth) | 201: Létrehozott alkatrész adatai | 201: Létrehozott alkatrész adatai | 2026. 4. 14. 12:13 |
| **brands** | Nem létező márka módosítása (Auth) | 404: Márka nem található | 500: Internal server error | 2026. 4. 14. 12:16 |
| **parts** | Nem létező alkatrész módosítása (Auth) | 500: Internal server error | 500: Internal server error | 2026. 4. 14. 12:17 |
| **parts** | Alkatrész módosítás üres adatokkal (Auth) | 400: Bad Request | 400: partName should not be empty | 2026. 4. 14. 12:19 |
| **parts** | Alkatrész módosítása (Auth) | 201: Alaktrész adatai | 200: Alkatrész adatai | 2026. 4. 14. 12:22 |
| **parts** | Nem létező alkatrész törlése (Auth) | 500: Internal server error | 500: Internal server error | 2026. 4. 16. 8:40 |
| **parts** | Alkatrész törlése (Auth) | 200: Törölt alkatrész adatai | 200: Törölt alkatrész adatai | 2026. 4. 16. 8:41 |
| **users** | Nem létező felhasználó módosítása (Auth) | 500: Internal server error | 500: Internal server error | 2026. 4. 16. 8:58 |
| **users** | Felhasználó módosítás üres adatokkal (Auth) | 400: Bad Request | 400: Bad Request (Validation Errors) | 2026. 4. 16. 9:02 |
| **users** | Felhasználó módosítása (Auth) | 201: Felhasználó adatai | 200: Felhasználó adatai | 2026. 4. 16. 9:04 |
| **users** | Nem létező felhasználó törlése (Auth) | 500: Internal server error | 500: Internal server error | 2026. 4. 16. 9:06 |
| **users** | Felhasználó törlése (Auth) | 200: Törölt felhasználó adatai | 200: Törölt felhasználó adatai | 2026. 4. 16. 9:08 |
| **builds** | Összeállítás létrehozás üres adatokkal (Auth) | 400: Bad Request | 400: buildName/buildVisible error | 2026. 4. 16. 9:11 |
| **builds** | Összeállítás létrehozása (Auth) | 201: Létrehozott összeállítás adatai | 201: Létrehozott összeállítás adatai | 2026. 4. 16. 9:16 |
| **builds** | Nem létező összeállítás módosítása (Auth) | 500: Internal server error | 500: Internal server error | 2026. 4. 16. 9:20 |
| **builds** | Összeállítás módosítás üres adatokkal (Auth) | 400: Bad Request | 400: Validation error | 2026. 4. 16. 9:22 |
| **builds** | Összeállítás módosítása (Auth) | 200: Összeállítás adatai | 200: Összeállítás adatai | 2026. 4. 16. 9:28 |
| **builds** | Nem létező összeállítás törlése (Auth) | 500: Internal server error | 500: Internal server error | 2026. 4. 16. 9:30 |
| **builds** | Összeállítás törlése (Auth) | 200: Törölt összeállítás adatai | 200: Törölt összeállítás adatai | 2026. 4. 16. 9:31 |
| **comments** | Komment létrehozás üres adatokkal (Auth) | 400: Bad Request | 400: Missing content/IDs | 2026. 4. 16. 9:33 |
| **comments** | Komment létrehozás nem létező build-el (Auth) | 400: Bad Request | 500: Internal server error | 2026. 4. 16. 9:35 |
| **comments** | Komment létrehozása (Auth) | 201: Komment adatai | 201: Komment adatai | 2026. 4. 16. 9:37 |
| **comments** | Nem létező komment módosítása (Auth) | 500: Internal server error | 500: Internal server error | 2026. 4. 16. 10:00 |
| **comments** | Komment módosítás üres adatokkal (Auth) | 400: Bad Request | 400: Validation error | 2026. 4. 16. 10:08 |
| **comments** | Komment módosítása (Auth) | 200: Komment adatai | 200: Komment adatai | 2026. 4. 16. 10:10 |
| **comments** | Nem létező komment törlése (Auth) | 500: Internal server error | 500: Internal server error | 2026. 4. 16. 10:11 |
| **comments** | Komment törlése (Auth) | 200: Komment adatai | 200: Komment adatai | 2026. 4. 16. 10:13 |