# KidsPlayer 0.4 – Elternzugriff

Die Android-App zeigt die Kinderoberfläche und behält den lokalen Adminbereich. Im Browser liefert der Worker **kidsplayer-admin-frontend** die Dateien aus dem benachbarten Ordner `static`. Er leitet Anfragen unter `/api/` intern über die Dienstbindung **API** an **kidsplayer-api** weiter. Nur dieser Worker erhält die D1-Bindung **DB**. Beide Geräte verwenden die Frontend-Adresse zum Koppeln.

## Lokale Prüfung

Mit Node.js 24 im Ordner cloudflare: `node --test test.mjs`. Der Vertragstest verwendet SQLite im Arbeitsspeicher, beide Worker-Handler und simulierte Gerätequittungen. Für eine Vorschau oder spätere Veröffentlichung die mitgelieferte Ordnerstruktur beibehalten, damit Wrangler die statischen Dateien findet.

## Spätere Veröffentlichung durch den Kontoinhaber

1. Im Ordner cloudflare mit Node.js und pnpm die Abhängigkeiten installieren: `pnpm install --frozen-lockfile`. Danach `pnpm exec wrangler login` ausführen und das eigene Cloudflare-Konto bestätigen.
2. Die bestehende Datenbank und Worker-Namen in api.jsonc und frontend.jsonc prüfen. Die Migration erzeugt ausschließlich neue Tabellen mit Präfix kp_. Bestehenden D1-Datenbestand vor der Veröffentlichung sichern.
3. `pnpm exec wrangler d1 migrations apply kidsplayer-benutzerverwaltung --remote -c api.jsonc` ausführen.
4. `pnpm exec wrangler deploy -c api.jsonc` ausführen. Der bisherige Statusendpunkt und der bestehende Heartbeat bleiben verfügbar. Die Anmeldung bleibt bis zur Einrichtung des Secrets gesperrt.
5. Mit `pnpm exec wrangler secret put PARENT_PASSWORD -c api.jsonc` ein eindeutiges, zufällig erzeugtes Passwort mit mindestens 24 Zeichen aus dem Passwortmanager setzen. Den Elternnamen legt PARENT_NAME in api.jsonc fest (Vorgabe: Eltern). Das Passwort ausschließlich in der verdeckten Eingabe eingeben.
6. Mit `pnpm exec wrangler deploy -c frontend.jsonc` die Elternansicht veröffentlichen.
7. Am Elternhandy https://kidsplayer-admin-frontend.merkel-elias2007.workers.dev öffnen. Am Huawei unter Admin → Elterngeräte verbinden dieselbe Basisadresse wählen. Code erstellen und innerhalb von fünf Minuten im angemeldeten Browser eingeben. Den angezeigten Elternnamen am Huawei bestätigen und in den aktiven Kiosk zurückkehren. Die Cloud-Version nutzt den Zahl-/Buchstabencode.
8. Gerät über Mobilfunk sperren, Rückmeldung und tatsächliche Gerätesperre prüfen, wieder freigeben. Einmal offline wiederholen. Die Kennzeichnung „Übernommen“ setzt die Antwort des Huawei voraus.

## Bedienung

Ein bestätigter Elternbrowser verwaltet ein Huawei. Der Kopplungscode wird nur einmal bestätigt. Ein weiterer Browser muss nach dem Entkoppeln lokal neu bestätigt werden. Anmeldung und Gerätezugang verwenden getrennte Zugangsnachweise. Die Endpunkte /api/health und /api/devices/heartbeat bleiben mit dem vorhandenen Dienst kompatibel.

Wochenplan, Bonus, Zeitanfragen, Kinderoberfläche, App-Sperren, App-Auswahl, Budget-Apps, Minutenwarnung, Favoriten, Sticker und Hintergrund lassen sich lokal und über den Elternbrowser bedienen. Für die Wochenansicht die Datenfreigabe am Huawei einschalten. App-Einzelzeiten erfordern die zusätzliche Freigabe. Android-Systemdialoge, PIN, Nutzungszugriff, Geräteverwalter und technische Wartung werden direkt am Huawei bedient.

Ein vom Browser gewähltes Foto wird verkleinert und als Fernauftrag in D1 gespeichert. Ein am Huawei gewähltes Galeriebild bleibt auf dem Gerät. Die App zieht Änderungen nur bei aktivem, gekoppeltem Kiosk außerhalb einer lokalen Admin-Sitzung ab.
