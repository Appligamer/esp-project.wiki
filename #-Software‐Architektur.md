

## Backend – FastAPI
- API für ESP32 & WebUI
- Module (Wetter, Netzwerk, Server, Remote)
- Datenhaltung (SQLite / SQLModel)
- Authentifizierung (JWT oder API-Key)
- Modular: Jede Funktion als eigenständiges Plugin

## Frontend / WebUI
- Home-Bildschirm mit Icons für Module
- Sperrbildschirm (Passwort)
- Anzeige von ESP-Status, Server-Status und Modulen
- Kommunikation via REST / Websocket

## ESP32-Firmware
- Anzeigen von Mini-Apps (Sensorwerte, Status)
- Passwortgeschützt, leichte Verschlüsselung lokaler Daten
- Kommunikation mit Server über JSON / REST / optional Websocket
