# Songo Online

> « Sème. Réfléchis. Conquiers. » — « Aleh. Alang. Adzi. »

Plateforme mondiale du jeu de **Songo** (famille mancala, peuple Ékang d'Afrique centrale) — modèle Chess.com pour un jeu millénaire du Cameroun, Gabon, Guinée Équatoriale et Congo.

## Documents de référence

- `CDC_Songo_Online_v1.1.html` — Cahier des charges v1.1 (référence active)
- `CDC_Songo_Online.html` — Cahier des charges v1.0 (historique)
- `Resume_Livre_Songo.html` — Synthèse du livre de V. Debomame Zue Ntougou (2021)

## Stack (MVP)

- Monorepo **pnpm + Turborepo** : `apps/web`, `apps/api`, `packages/engine`
- **TypeScript** moteur de jeu partagé client/serveur
- **Next.js 15** (App Router) + Tailwind + shadcn/ui
- **NestJS** + Socket.IO + **PostgreSQL** + **Redis**
- Hébergement : **Fly.io** (Paris + Johannesburg) + **Neon** + **Upstash**

## Portée MVP

Systèmes **Mgpwém-Gabon** (seuil victoire : 36 pions) et **Angbwé** (initiation).
