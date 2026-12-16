# VfL Emslage Mannschaftskasse

Eine `index.html` ohne Build-Schritt (leicht zu warten) plus Supabase. Rechte werden in der Datenbank geprüft.

## 1. Datenbank einrichten (einmalig)
supabase.com → Projekt `vfl-emslage` → SQL Editor → Inhalt von `supabase/schema.sql` einfügen → Run.
Unten erscheinen `team_code` und `einmaliger_admin_code`: beide notieren.

## 2. Lokal starten
Im Ordner: `python3 -m http.server 8000` (Windows: `py -m http.server 8000`), dann http://localhost:8000 öffnen.

## 3. Admin werden
Mit dem **Admin-Code** als Team-Code, deinem Namen und deiner PIN anmelden. Der Code gilt nur einmal.
Die Mannschaft nutzt danach den Team-Code (steht in der App unter „Team“).
Neue Mitglieder schaltest du unter „Team“ frei (Name antippen → Speichern). Man bleibt 90 Tage angemeldet.
Handy verloren: neue PIN für das Mitglied setzen, das meldet alle seine Geräte ab.

## 4. GitHub und online stellen
1. github.com → New repository (`vfl-kasse`, Public).
2. „uploading an existing file“ → alle Dateien und den Ordner `supabase` hineinziehen → Commit.
3. Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save.

Die App läuft dann unter `https://DEINNAME.github.io/vfl-kasse/`.

## Konfiguration
`config.js` enthält Projekt-URL und *publishable* Key. Beide dürfen öffentlich sein.
Niemals den `service_role`- bzw. Secret-Key oder die Team-Codes einchecken.

## Gut zu wissen
- Weitere Mannschaft: neue Zeile in `teams` (wie am Ende von `schema.sql`).
- Jeder mit Team-Code kann beitreten. Ohne Freischaltung sieht niemand Daten.
- Kostenlose Supabase-Projekte pausieren nach längerer Ruhe und lassen sich im Dashboard wieder starten.
