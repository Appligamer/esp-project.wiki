<html>
<body>
<!--StartFragment--><h2 data-start="341" data-end="355"><strong data-start="344" data-end="355">1. Home</strong></h2>
<p data-start="356" data-end="441"><strong data-start="356" data-end="365">Ziel:</strong> Überblick über das Projekt, seine Vision und die wichtigsten Komponenten.</p>
<p data-start="443" data-end="456"><strong data-start="443" data-end="454">Inhalt:</strong></p>
<ul data-start="457" data-end="652">
<li data-start="457" data-end="491">
<p data-start="459" data-end="491">Projektname &amp; Kurzbeschreibung</p>
</li>
<li data-start="492" data-end="527">
<p data-start="494" data-end="527">Übersicht: ESP32, Server, WebUI</p>
</li>
<li data-start="528" data-end="580">
<p data-start="530" data-end="580">Grundidee: modular, erweiterbar, Dashboard-artig</p>
</li>
<li data-start="581" data-end="652">
<p data-start="583" data-end="652">Hinweise zum Sicherheitsfokus: Passwortschutz auf ESP, Server lokal</p>
</li>
</ul>
<p data-start="654" data-end="673"><strong data-start="654" data-end="671">Beispieltext:</strong></p>
<blockquote data-start="674" data-end="926">
<p data-start="676" data-end="926">Dies ist ein modular aufgebautes Kontrollsystem, bestehend aus einem ESP32 als Client, einem Heimserver als zentrale Logik und einer WebUI als Dashboard. Ziel ist ein leicht erweiterbares System mit Home-Bildschirm, Apps/Modulen und Remote-Steuerung.</p>
</blockquote>
<hr data-start="928" data-end="931">
<h2 data-start="933" data-end="951"><strong data-start="936" data-end="951">2. Hardware</strong></h2>
<p data-start="952" data-end="1024"><strong data-start="952" data-end="961">Ziel:</strong> Alle Hardware-Komponenten auflisten und Funktionen erklären.</p>
<p data-start="1026" data-end="1056"><strong data-start="1026" data-end="1054">Unterseiten / Sektionen:</strong></p>
<ul data-start="1057" data-end="1156">
<li data-start="1057" data-end="1066">
<p data-start="1059" data-end="1066">ESP32</p>
</li>
<li data-start="1067" data-end="1092">
<p data-start="1069" data-end="1092">Touchscreen / Display</p>
</li>
<li data-start="1093" data-end="1119">
<p data-start="1095" data-end="1119">Server-PC / Heimserver</p>
</li>
<li data-start="1120" data-end="1156">
<p data-start="1122" data-end="1156">Zusätzliche Sensoren oder Module</p>
</li>
</ul>
<p data-start="1158" data-end="1173"><strong data-start="1158" data-end="1171">Beispiel:</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Gerät | Aufgabe | Besonderheiten
-- | -- | --
ESP32 | Client / Fernbedienung / Sensor | Passwortschutz, Display, WLAN
Server | Zentraler Rechenkern | FastAPI Backend, Datenhaltung, Plugin-System
Display | Anzeige | 2,8" oder 3,2", Touchscreen

</div></div>
<hr data-start="2391" data-end="2394">
<h2 data-start="2396" data-end="2419"><strong data-start="2399" data-end="2419">5. Kommunikation</strong></h2>
<p data-start="2420" data-end="2479"><strong data-start="2420" data-end="2429">Ziel:</strong> Alle Verbindungen und Protokolle dokumentieren.</p>
<p data-start="2481" data-end="2497"><strong data-start="2481" data-end="2495">Sektionen:</strong></p>
<ul data-start="2498" data-end="2634">
<li data-start="2498" data-end="2548">
<p data-start="2500" data-end="2548">ESP → Server: REST / JSON / Websocket, API-Key</p>
</li>
<li data-start="2549" data-end="2583">
<p data-start="2551" data-end="2583">Server → ESP: JSON / Websocket</p>
</li>
<li data-start="2584" data-end="2634">
<p data-start="2586" data-end="2634">Frontend → Server: REST / Websocket, JWT Token</p>
</li>
</ul>
<p data-start="2636" data-end="2735"><strong data-start="2636" data-end="2648">Hinweis:</strong> Kommunikation innerhalb des Heimnetzes, leichte Verschlüsselung auf ESP ausreichend.</p>
<hr data-start="2737" data-end="2740">
<h2 data-start="2742" data-end="2762"><strong data-start="2745" data-end="2762">6. Sicherheit</strong></h2>
<p data-start="2763" data-end="2810"><strong data-start="2763" data-end="2772">Ziel:</strong> Sicherheitsmaßnahmen dokumentieren.</p>
<p data-start="2812" data-end="2828"><strong data-start="2812" data-end="2826">Sektionen:</strong></p>
<ul data-start="2829" data-end="3041">
<li data-start="2829" data-end="2857">
<p data-start="2831" data-end="2857">Passwortschutz auf ESP32</p>
</li>
<li data-start="2858" data-end="2902">
<p data-start="2860" data-end="2902">Leichte lokale Verschlüsselung auf ESP32</p>
</li>
<li data-start="2903" data-end="2939">
<p data-start="2905" data-end="2939">API-Key / JWT für Serverzugriffe</p>
</li>
<li data-start="2940" data-end="2971">
<p data-start="2942" data-end="2971">Sperrbildschirm im Frontend</p>
</li>
<li data-start="2972" data-end="3041">
<p data-start="2974" data-end="3041">Keine Vollverschlüsselung auf Server notwendig (lokales Heimnetz)</p>
</li>
</ul>
<hr data-start="3043" data-end="3046">
<h2 data-start="3048" data-end="3078"><strong data-start="3051" data-end="3078">7. Installation &amp; Setup</strong></h2>
<p data-start="3079" data-end="3141"><strong data-start="3079" data-end="3088">Ziel:</strong> Schritt-für-Schritt-Anleitung für jede Komponente.</p>
<p data-start="3143" data-end="3161"><strong data-start="3143" data-end="3159">Unterseiten:</strong></p>
<ul data-start="3162" data-end="3301">
<li data-start="3162" data-end="3212">
<p data-start="3164" data-end="3212">Backend Setup (FastAPI + Python, Dependencies)</p>
</li>
<li data-start="3213" data-end="3260">
<p data-start="3215" data-end="3260">Frontend Setup (WebUI / React oder Vanilla)</p>
</li>
<li data-start="3261" data-end="3301">
<p data-start="3263" data-end="3301">ESP32 Setup (WiFi, API-Key, Flashen)</p>
</li>
</ul>
<p data-start="3303" data-end="3327"><strong data-start="3303" data-end="3325">Beispiel: Backend:</strong></p>
<pre class="overflow-visible!" data-start="3328" data-end="3453"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> backend
python -m venv venv
</span><span><span class="hljs-built_in">source</span></span><span> venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
</span></span></code></div></div></pre>
<hr data-start="3455" data-end="3458">
<h2 data-start="3460" data-end="3485"><strong data-start="3463" data-end="3485">8. Projektstruktur</strong></h2>
<p data-start="3486" data-end="3543"><strong data-start="3486" data-end="3495">Ziel:</strong> Übersicht über die Ordner- und Dateistruktur.</p>
<pre class="overflow-visible!" data-start="3545" data-end="3784"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/project-root
├── backend/
│   ├── </span><span><span class="hljs-selector-tag">main</span></span><span><span class="hljs-selector-class">.py</span></span><span>
│   ├── core/
│   ├── modules/
│   └── requirements</span><span><span class="hljs-selector-class">.txt</span></span><span>
├── frontend/
│   ├── </span><span><span class="hljs-attribute">src</span></span><span>/
│   └── package</span><span><span class="hljs-selector-class">.json</span></span><span>
├── esp32/
│   ├── </span><span><span class="hljs-selector-tag">main</span></span><span>/
│   ├── wifi_setup</span><span><span class="hljs-selector-class">.cpp</span></span><span>
│   └── platformio</span><span><span class="hljs-selector-class">.ini</span></span><span>
└── README</span><span><span class="hljs-selector-class">.md</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3786" data-end="3789">
<h2 data-start="3791" data-end="3827"><strong data-start="3794" data-end="3827">9. Nächste Schritte / Roadmap</strong></h2>
<p data-start="3828" data-end="3880"><strong data-start="3828" data-end="3837">Ziel:</strong> Projektplanung und nächste Meilensteine.</p>
<ul data-start="3882" data-end="4095">
<li data-start="3882" data-end="3924">
<p data-start="3884" data-end="3924">Server &amp; Backend Module implementieren</p>
</li>
<li data-start="3925" data-end="3969">
<p data-start="3927" data-end="3969">ESP32 Passwortschutz + Testkommunikation</p>
</li>
<li data-start="3970" data-end="4000">
<p data-start="3972" data-end="4000">Frontend Dashboard &amp; Icons</p>
</li>
<li data-start="4001" data-end="4051">
<p data-start="4003" data-end="4051">Modul-Erweiterungen (Wetter, Netzwerk, Remote)</p>
</li>
<li data-start="4052" data-end="4095">
<p data-start="4054" data-end="4095">Optional: 2FA / OTA Updates / NAS-Modul</p>
</li>
</ul>
<hr data-start="4097" data-end="4100">
<h2 data-start="4102" data-end="4116"><strong data-start="4105" data-end="4116">10. FAQ</strong></h2>
<p data-start="4117" data-end="4158"><strong data-start="4117" data-end="4126">Ziel:</strong> Häufige Fragen dokumentieren.</p>
<ul data-start="4160" data-end="4418">
<li data-start="4160" data-end="4241">
<p data-start="4162" data-end="4241">Kann man mehrere Module gleichzeitig nutzen? → Ja, alles modular &amp; unabhängig</p>
</li>
<li data-start="4242" data-end="4318">
<p data-start="4244" data-end="4318">Muss das System verschlüsselt sein? → Nur ESP32, Server lokal unkritisch</p>
</li>
<li data-start="4319" data-end="4418">
<p data-start="4321" data-end="4418">Wie füge ich neue Module hinzu? → Ordner im <code data-start="4365" data-end="4375">modules/</code> anlegen, Router + Service implementieren</p></li></ul><!--EndFragment-->
</body>
</html>