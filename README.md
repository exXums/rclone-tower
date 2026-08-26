# rclone-tower – OAuth-Pflichtseiten

Statische Mini-Webseite für GitHub Pages. Sie existiert aus genau einem
Grund: Google verlangt für den **Produktionsmodus** einer OAuth-App eine
öffentlich erreichbare Startseite und eine Datenschutzerklärung. Ohne diese
URLs bleibt die App im Test-Modus, und dort laufen OAuth-Refresh-Tokens nach
7 Tagen ab — was für ein unbeaufsichtigtes Backup-Setup unbrauchbar ist.

Die zugehörige OAuth-App `rclone-tower` ist rein privat: rclone läuft auf
einem privaten Unraid-Homeserver und sichert per Restic verschlüsselte
Backups ins eigene Google Drive (Scope
`https://www.googleapis.com/auth/drive`). Die App wird **nicht** zur
Google-Verifizierung eingereicht; die Warnung „nicht überprüfte App" beim
Autorisieren ist bekannt und akzeptiert.

## Inhalt

| Datei          | Zweck                                                  |
| -------------- | ------------------------------------------------------ |
| `index.html`   | Startseite (Homepage-URL für die Google Cloud Console) |
| `privacy.html` | Datenschutzerklärung (Privacy-Policy-URL)              |
| `terms.html`   | Nutzungsbedingungen (Terms-of-Service-URL, optional)   |
| `style.css`    | Gemeinsames Stylesheet                                 |

Reines HTML + CSS, kein Build-Step, kein JavaScript, keine externen
Ressourcen (keine Fonts, CDNs oder Tracker). Das ist Absicht: Die
Datenschutzerklärung behauptet, dass nichts geladen wird — also darf auch
nichts geladen werden. Bei Änderungen bitte so lassen.

Alle Seiten sind zweisprachig: Deutsch zuerst, englische Fassung darunter
auf derselben Seite.

## Veröffentlichung

GitHub Pages im Repo aktivieren: **Settings → Pages → Deploy from a
branch**, Branch auswählen, Ordner `/ (root)`. Die URLs dann in der Google
Cloud Console unter **APIs & Services → OAuth consent screen** (Branding)
eintragen und den Publishing-Status auf „In production" stellen.

Bei inhaltlichen Änderungen an `privacy.html` oder `terms.html` das
„Stand:"-Datum auf den Seiten aktualisieren.

## Hinweis zum Impressum

Rein private, nicht-kommerzielle Webseiten haben in Deutschland nach
§ 5 DDG in der Regel **keine Impressumspflicht** — die gilt für geschäftsmäßige,
in der Regel gegen Entgelt angebotene Telemedien. Diese Seite bewirbt
nichts, verkauft nichts und richtet sich an niemanden. Das ist aber keine
Rechtsberatung: Sollte sich die Nutzung der Seite ändern (z. B. öffentliches
Anbieten der App), die Impressumsfrage neu einschätzen. Bewusst ist hier
keine Wohnanschrift hinterlegt; als Kontakt genügt die E-Mail-Adresse auf
den Seiten.
