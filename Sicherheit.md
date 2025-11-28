# Sicherheit

## ESP32
- Passwortschutz beim Start
- Leichte Verschlüsselung für lokale Daten

## Server
- Interner Zugriff, API-Key oder JWT für ESP
- Keine Vollverschlüsselung nötig, da Heimnetz

## Frontend
- Passwort-Login
- Optional 2FA später

## Kommunikation
- Lokal, verschlüsselt nur bei Bedarf (z. B. TLS für Websocket/REST)
