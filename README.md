# Veille d'offres Data & IA à Londres (n8n)

Workflow n8n qui collecte des offres Data & IA à Londres (Reed, Adzuna, Jooble, JSearch), garde celles dont l'employeur figure au registre officiel des sponsors de visa (gov.uk), les note avec Gemini et envoie par e-mail les 10 meilleures le lundi et le jeudi.

## Fonctionnement
1. Collecte sur 4 sources, une requête par intitulé de poste.
2. Normalisation et règles d'exclusion : doublon (C1), offre de plus de 14 jours (C2), poste senior (C3), stage/freelance (C4).
3. Filtre sur le registre des sponsors de visa.
4. Score par Gemini, puis e-mail des 10 offres.
5. Mémoire des offres déjà envoyées (30 jours) pour ne jamais renvoyer la même.
6. Si toutes les sources sont en panne, le workflow s'arrête sans toucher à l'historique.

## Utiliser
Importer `workflow.json` dans n8n, puis configurer vos credentials (Reed, Adzuna `app_id`/`app_key`, Gemini, Gmail) et remplacer l'adresse du nœud d'envoi. Aucune clé n'est dans ce dépôt.

Outils : n8n, Gemini, API Reed / Adzuna / Jooble / JSearch.
