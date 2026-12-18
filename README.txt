KASSENKOMPASS – PWA VOLLVERSION
================================

Enthalten:
- Vollständige ursprüngliche KassenKompass-Anwendung
- Buchungen anlegen, bearbeiten und löschen (mit Löschbestätigung)
- Belege fotografieren, hochladen und anzeigen
- Erstattungen und Personenübersichten
- Jahresauswertungen, Monatsvergleich und Excel-Export
- Änderungsverlauf, Papierkorb, JSON-Backup und Wiederherstellung
- OneDrive-Synchronisierung inklusive Sicherungen und Konfliktschutz
- Modernisierte responsive Oberfläche und integriertes Logo
- Installierbare PWA mit Offline-Hinweis und Update-Benachrichtigung

WICHTIG: Bestehende OneDrive-Daten bleiben erhalten.
Die OneDrive-Verbindung, CLIENT_ID, SHARE_ID und das JSON-Datenformat
wurden aus der bisherigen Vollversion übernommen. Die App legt keine
neue leere Kasse an, wenn KassenKompass.json bereits vorhanden ist.

UPLOAD AUF GITHUB
1. ZIP entpacken.
2. Im Repository CaptainAsbach/Kassenkompass die vorhandene index.html
   durch die neue index.html ersetzen.
3. manifest.webmanifest und sw.js ebenfalls ersetzen.
4. Den Ordner icons vollständig hochladen (mit den drei PNG-Dateien).
5. apple-touch-icon.png hochladen.
6. Änderungen committen und kurz warten, bis GitHub Pages aktualisiert ist.

NICHT LÖSCHEN:
Die Datei KassenKompass.json in OneDrive nicht löschen oder ersetzen.
Sie enthält eure gemeinsamen Kassendaten.

OFFLINE:
Die App-Oberfläche kann aus dem Cache starten. Microsoft-Anmeldung,
OneDrive-Daten und Synchronisierung benötigen weiterhin Internet.
