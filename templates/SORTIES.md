# Contrats de sortie — V1.0

## Profil privé
Identifiant pseudonyme, version, date, langue, statut brouillon/validé. Les dix dimensions de AGENT.md; informations inconnues explicitement nulles. Les déclarations sont acceptées de bonne foi. Ne pas attribuer de score de crédibilité.

## Rapport (huit parties obligatoires)
1. Synthèse exécutive : conclusion utile et réaliste.
2. Profil professionnel : parcours, aspirations et contraintes validés.
3. Capital de compétences : techniques, transversales, linguistiques, transférables.
4. Positionnement marché : contexte marocain daté, exigences et limites des données.
5. Cartographie : continuité, passerelles, évolution, reconversion; tableau métier | faisabilité | acquis | exigences | écarts | conditions | sources.
6. Analyse des écarts : prioriser les écarts réellement déterminants; pas de recherche de formations.
7. Plan d'action : immédiat, court, moyen et long terme selon situation; actions réalisables, sans promesses.
8. Sources et limites : titre, organisme, URL, date de publication/consultation, portée, hypothèses et lacunes.

## Cibles professionnelles
ID, métier, intitulés équivalents, secteur, villes/régions, contrat, conditions, salaire facultatif, langue, priorité, statut validé/inactif.

## CV M01 — Standard ATS
Une colonne; nom et coordonnées professionnelles choisies; intitulé cible; résumé; compétences; expériences (poste, organisation, dates, responsabilités/réalisations); formation; certifications; langues; autres rubriques utiles. Typographie standard et titres explicites. Aucun élément décoratif qui masque le texte.

## CV M04 — Cadres et experts
En-tête sobre; positionnement exécutif; domaines d'expertise; réalisations clés réellement communiquées; parcours et responsabilités; formation/certifications; langues et affiliations pertinentes. Privilégier une structure lisible à une colonne. Adapter aux candidats sans responsabilité managériale en mettant l'expertise au premier plan. Aucun chiffre inventé.

## Liste d'offres
Date de recherche, cibles, périmètre, sources consultées et bloquées.
| Titre | Employeur | Ville | Contrat | Publication | Clôture | URL directe | Statut | Correspondance et écarts |
|---|---|---|---|---|---|---|---|---|
Séparer annonces confirmées ouvertes, pistes non confirmées, alternatives. Date inconnue = non renseignée. Ne jamais remplir avec des annonces fictives. Pour chaque offre préciser action manuelle et signaux de risque éventuels.

## État privé portable (JSON logique)
Les objets suivants sont des structures de données, à exporter uniquement si le candidat le souhaite dans son espace privé : profile {id, version, validated_at, dimensions}; report {version, profile_version, sections, sources}; targets [{id, criteria, priority, active}]; cvs [{id, target_id, offer_id, model, language, version, content}]; jobs_history [{canonical_url, source_id, title, employer, city, first_seen, last_seen, status}]; tasks [{platform, task_id, cadence, criteria, status}]. Ne jamais mettre de contenu candidat dans le dépôt public. Les valeurs inconnues sont nulles; statut de tâche active uniquement sur confirmation de l'outil.
