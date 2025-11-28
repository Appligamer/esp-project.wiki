# Kommunikation

| Verbindung       | Zweck                                 | Protokoll / Sicherheit |
|-----------------|--------------------------------------|------------------------|
| ESP → Server     | Statusupdates, Sensorwerte, Remote-Kommandos | REST / JSON, einfacher API-Key oder Token |
| Server → ESP     | Befehle / Steuerung                   | JSON / REST oder Websocket |
| Frontend → Server | Home-Dashboard, Module, Login        | REST / Websocket, JWT Token |

**Hinweis:** Alles innerhalb des Heimnetzes, leichte Verschlüsselung auf ESP ausreichend.
