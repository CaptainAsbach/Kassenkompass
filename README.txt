KassenKompass – Firebase Push Integration (Client-Seite)

Enthaltene Dateien:
- index.html: bisherige KassenKompass-App mit Firebase Messaging, Aktivieren/Deaktivieren der Push-Berechtigung und lokaler Speicherung des FCM-Geräte-Tokens.
- sw.js: Service Worker mit bestehender Offline-/Update-Funktion und Firebase-Hintergrundnachrichten.

WICHTIG:
Diese Version richtet den Browser bzw. das installierte PWA-Gerät für Firebase Cloud Messaging ein und speichert den FCM-Geräte-Token lokal im Browser.
Sie kann noch keine Nachrichten selbstständig an alle Geräte versenden. Dafür ist im nächsten Schritt ein sicherer Push-Sender/Backend erforderlich. Es wurden keine privaten Firebase-Schlüssel in die Dateien eingebaut.

Wenn der Push-Sender fertig eingerichtet ist, werden die Geräte-Tokens dort registriert und die Benachrichtigungen können ausgelöst werden.
