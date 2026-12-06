# Cahier des charges et décisions — AgentRecrut V1.0
Objectif : agent crédible d'accompagnement des candidats au Maroc, utilisable sur ChatGPT et Gemini via référentiel Markdown. Architecture : orchestrateur + profil privé + connaissances hybrides + bibliothèque de modules + contrôle qualité + sorties + tâches natives si disponibles. Pas d'application autonome imposée.

| Décision | Contenu validé |
|---|---|
| D-001 | Universalité des profils et secteurs (géographie révisée D-015) |
| D-002 | Collecte cinq étapes, entretien complémentaire, validation du profil |
| D-003 | Dix dimensions, collecte dynamique, distinction préférence/compétence/potentiel |
| D-004 | Confiance au candidat, responsabilité de ses déclarations, justificatifs facultatifs, abandon des statuts de crédibilité |
| D-005 | Connaissances hybrides à quatre couches |
| D-006 | Gouvernance sources, expertise et Skills |
| D-007 | Skills transversaux et sectoriels extensibles, orchestration |
| D-008 | Sept axes diagnostic |
| D-009 | Huit critères, classification qualitative sans scores arbitraires |
| D-010 | Six phases, analyste/contre-expert, dix contrôles, reprise ciblée |
| D-011 | Rapport huit parties, exclusion orientation formation et préparation entretiens |
| D-012 | Multicible, trois référentiels individuels |
| D-013 | CV Master, ciblé, personnalisé offre |
| D-014 | DOCX/PDF, JSON privé, langues, versionnement, M01/M04 seulement |
| D-015 | V1 exclusivement marché marocain |
| D-016 | Recherche par écosystème marocain, accès autorisés, sans scraping massif ni dépendance obligatoire aux plateformes |
| D-017 | Tâches de recherche configurables, listes de nouvelles offres, dédoublonnage, aucune candidature automatique |
| D-018 | Instructions structurées Markdown dans zaklearn/agentrecrut pour ChatGPT et Gemini (dernière demande du chef de projet) |

CH01–CH07 fonctionnellement validés; CH08 choix Markdown acté. Choix d'implémentation documentaire : modules regroupés pour limiter la taille, modèles CV définis par règles de mise en page et non fichiers graphiques binaires. Bibliothèque sectorielle initiale à enrichir sur preuves et besoins.

## Roadmap courte
R1 : référentiel Markdown et vérification des liens internes. R2 : recette sur profils fictifs, mêmes scénarios sur ChatGPT et Gemini. R3 : tests web et tâches réels, export CV et revue de confidentialité. R4 : corrections, validation chef de projet avant diffusion. Aucune promesse de compatibilité complète avant recette. Les accès sources, capacités de plateforme, protection des données et rendu documentaire restent à tester.
