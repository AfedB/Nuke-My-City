# OPS — nuke-my-city

> ℹ️ **Toute l'infra partagée (accès VPS, SSH, Docker, backups, TLS, monitoring) : `D:\dev\infra\OPS.md`** — lire son « 🤖 Guide agent » avant toute commande SSH. Ce stub ne contient que ce qui est propre au projet.

## Ce que ce projet utilise sur le VPS

- **Base `nukemycity`** (password : `.env.local` du projet)
  - Runtime : `nukemycity_app` via `db.contratlocationfacile.fr:6432/nukemycity?sslmode=verify-full`
  - Migrations DDL : `nukemycity_migrator` via tunnel SSH → `127.0.0.1:5433/nukemycity` (procédure dans l'OPS infra)
  - Propriétaire non connecté : `nukemycity_owner`; l'ancien `nukemycity_user` est neutralisé
- Backup : automatique via le backup global (dump `nukemycity-*.sql.gz` chaque nuit + Google Drive)
