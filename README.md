Banking API: Authentication & Authorization Tests
Praktisches QA-Portfolio-Projekt zur Überprüfung von Authentifizierungs- und Autorisierungsmechanismen mit Postman und Newman.

Projektziel
Dieses Projekt demonstriert den Aufbau und die Automatisierung von API-Tests für:

Basic Authentication
Bearer Token Authentication
API-Key Header
HTTP Statuscodes
Positive und Negative Testfälle
Die Tests werden mit Postman entwickelt und mit Newman automatisiert ausgeführt.

Technologien
Postman
Newman
Newman HTML Extra Reporter
REST APIs
JSON
GitHub
Testabdeckung
Basic Authentication
Gültige Zugangsdaten → 200
Falsches Passwort → 401
Falscher Benutzername → 401
Kein Auth-Header → 401
Leeres Passwort → 401
Ungültiger Base64 Header → 401
Bearer Token
Gültiger Token → 200
Fehlender Token → 401
Falsches Schema → 401
Bearer ohne Token → 401
API Key
Header vorhanden → 200
Header fehlt → 200
Hinweis: httpbin validiert keine echten API Keys. Es wird nur geprüft, ob der Header korrekt übertragen wird.

HTTP Status Codes
401 Unauthorized
403 Forbidden
404 Not Found
500 Internal Server Error
Projekstruktur
banking-api-auth-security-tests
│
├── README.md
├── .gitignore
│
├── docs
│   ├── auth-test-matrix.md
│   └── screenshots
│
├── postman
│   ├── collections
│   └── environments
│
└── reports


Ausführen

Newman installieren
npm install -g newman
npm install -g newman-reporter-htmlextra
(Newman Reporter erfolgreich installiert.)

Collection ausführen

newman run postman/collections/banking-auth.postman_collection.json ^
-e postman/environments/auth-public.postman_environment.json

HTML Report erstellen

newman run postman/collections/banking-auth.postman_collection.json ^
-e postman/environments/auth-public.postman_environment.json ^
-r cli,htmlextra ^
--reporter-htmlextra-export reports/auth-report.html

Roadmap

Basic Authentication
Bearer Token
API-Key Header Tests
HTTP Status Code Tests
JWT Claims und Ablaufdatum
OAuth2 mit Keycloak (Docker)
OWASP Juice Shop API Security Tests
GitHub Actions CI Pipeline
Automatische Newman-Ausführung

Bekannte Einschränkungen
httpbin.org validiert keine echten:

API Keys
JWT Signaturen
OAuth2 Scopes
OAuth2 Refresh Tokens
Die Plattform spiegelt Header zurück oder liefert definierte Statuscodes.

Daher werden einige Sicherheitsszenarien zunächst dokumentiert und später gegen reale Testsysteme umgesetzt.


Sicherheit
Alle Tests werden ausschließlich gegen:

öffentliche Trainingssysteme
lokale Docker-Container
eigene Entwicklungsumgebungen
durchgeführt.

Es werden keine Produktivsysteme getestet.