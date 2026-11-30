# CoachFlow

Plateforme de coaching : paiement → accueil → attribution d'un coach → première séance → portail membre.
Projet portfolio, données de démonstration uniquement.

## Architecture
- Monorepo pnpm : apps/web (React + Vite + TypeScript), apps/api (Hono + TypeScript), packages/shared (types et schémas Zod partagés)
- Base de données (plus tard) : Supabase / Postgres avec RLS

## Commandes
- `pnpm install` · `pnpm typecheck` · `pnpm lint` · `pnpm test`

## Conventions
- TypeScript strict, jamais de `any`
- Dates au format ISO complet avec fuseau (ex. 2026-12-03T15:00:00Z)
- Valeurs techniques sans accents (ex. "annulee"), accents seulement dans le texte affiché
- Petits commits, une branche par tâche

## Définition de « terminé »
- `pnpm typecheck` et `pnpm test` passent
- Toute nouvelle logique a un test ; toute correction de bogue ajoute un test qui échouait avant
- Ne jamais supprimer ni affaiblir un test pour le faire passer

## Interdits
- Ne jamais lire, créer ou modifier un fichier .env (utiliser .env.example)
- Ne pas ajouter de dépendance sans l'expliquer dans le résumé final
- Ne pas modifier CLAUDE.md ni .claude/settings.json