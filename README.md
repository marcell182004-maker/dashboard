# Nova Discord Bot Dashboard

Modernes, responsives Discord Bot Control Panel auf Basis von Next.js 16, React 19, TypeScript und Tailwind CSS.

## Funktionen

- Dark-Mode Discord SaaS-Oberfläche
- Responsive Sidebar und mobile Navigation
- Serverauswahl, Profilmenü und Benachrichtigungen
- Overview mit Live-ähnlichen Bot-Metriken
- Moderation, Auto Moderation, Welcome, Tickets, Logging, Giveaways, Custom Commands und Settings
- Interaktive Module, Formularfelder und Demo-Aktionsmeldungen
- Sichere Umgebungsvariablen-Vorlage für Discord und PostgreSQL

## Start

```bash
npm install
npm run dev
```

Danach `http://localhost:3000` öffnen.

## Discord-Integration

1. `.env.example` als `.env.local` kopieren.
2. In der Discord Developer Portal eine Application erstellen.
3. OAuth2 Client-ID, Client-Secret und Redirect-URI eintragen.
4. Bot-Token und PostgreSQL-Verbindung ergänzen.

Die aktuelle Ansicht ist eine sichere Demo ohne externe Zugangsdaten. Produktionseinbindung muss OAuth2-Callback, Session-Verifikation, Discord Guild-Permissions und serverseitige PostgreSQL-Abfragen ergänzen.

## Skripte

- `npm run dev` – Entwicklungsserver
- `npm run build` – Produktionsbuild
- `npm run start` – Produktionsserver
- `npm run lint` – ESLint Prüfung
