# Boîtes à livres autour de moi

Site statique (carte Leaflet + données OpenStreetMap) avec signalement du contenu des boîtes.

## Tester en local
Ouvre `index.html` dans un navigateur. Sans configuration, les signalements restent dans le navigateur.

## Partager les signalements (Supabase, offre gratuite)
1. Crée un projet sur supabase.com.
2. Dans SQL Editor, exécute :

```sql
create table reports (
  id bigint generated always as identity primary key,
  box_id bigint not null,
  title text not null check (char_length(title) <= 200),
  author text check (char_length(author) <= 200),
  created_at timestamptz not null default now(),
  taken_at timestamptz
);
create index on reports (box_id);
alter table reports enable row level security;
create policy "lecture" on reports for select using (true);
create policy "ajout" on reports for insert with check (taken_at is null);
create policy "pris" on reports for update using (taken_at is null) with check (taken_at is not null);
revoke update on reports from anon;
grant update (taken_at) on reports to anon;
```

3. Dans Project Settings > API, copie l'URL du projet et la clé `anon`.
4. Colle-les dans `CONFIG` en haut du script de `index.html`.

## Mise en ligne
Dépose le dossier sur Netlify, Cloudflare Pages ou GitHub Pages (HTTPS requis pour l'installation sur le téléphone et la géolocalisation).

## Prochaines étapes
Photos des boîtes, comptes ou limitation anti-spam, ajout de nouvelles boîtes dans OpenStreetMap, notifications.
