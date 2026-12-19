# WhatsApp LED Bridge

Ziel: Ein B.K. Light / iPixel-Color LED-Panel soll bei einer WhatsApp-Benachrichtigung nur ein WhatsApp-Symbol anzeigen. Nachrichtentexte werden ausdrücklich nicht angezeigt oder gespeichert.

## Aktueller Stand

- Erste Web-Bluetooth-Diagnoseseite.
- Verbindungsversuch und Erkennung des iPixel-BLE-Dienstes.
- Anzeige der Schreib- und Rückmeldekanäle.
- Noch keine Steuerdaten werden an das Panel gesendet.

## Start

1. Repository über GitHub Pages veröffentlichen (Settings → Pages → Deploy from a branch → main → /(root)).
2. Die veröffentlichte HTTPS-Seite in Chrome oder Edge auf einem Windows-PC öffnen.
3. B.K. Light Panel einschalten.
4. Auf „Bluetooth-Gerät suchen“ klicken und das LED-Gerät auswählen.

Web Bluetooth benötigt einen unterstützten Browser und eine sichere Verbindung (HTTPS oder localhost). iOS Safari ist für diesen BLE-Test nicht vorgesehen.

## BLE-Referenz

- Service: `0000fa01-0000-1000-8000-00805f9b34fb`
- Write: `0000fa02-0000-1000-8000-00805f9b34fb`
- Notify: `0000fa03-0000-1000-8000-00805f9b34fb`

Die UUIDs stammen aus öffentlich dokumentierten iPixel-Color/B.K. Light Referenzprojekten. Das tatsächliche Panel muss noch getestet werden.

## Wichtige Einschränkung

Eine normale Webseite auf iPhone/iPad kann WhatsApp-Benachrichtigungen nicht im Hintergrund auslesen. Für die spätere automatische Benachrichtigungserkennung wird voraussichtlich eine Android-App mit Notification Listener oder ein ständig laufender Helfer benötigt. Die App soll nur das Ereignis „WhatsApp-Benachrichtigung erhalten“ weitergeben, niemals den Nachrichtentext.

## Referenzen

- https://github.com/FRSname/iPIXEL-Control
- https://github.com/sphings79/ha-ble-led-pixel-display
