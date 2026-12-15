# datacarbu-agents

Agents Mastra de PleinPlein (projet DATACarbu, Routalis). Étape 8 du sujet : 5 agents, 7 outils, 2 workflows, jeu de 20 questions.

## Agents
| Agent | Rôle | Outils |
|---|---|---|
| `agent-superviseur` | Reçoit chaque demande et la confie au bon agent. Garde-fous : normalisation Unicode, détection d'injection de prompt | délègue aux 4 autres |
| `agent-stations` | Station la moins chère ou la plus proche, ruptures | geocoder-adresse, prix-temps-reel, stations-proches, sql-lecture-seule |
| `agent-prevision` | Tendance à 7 jours avec marge d'erreur, simulateur d'économies | lire-previsions, simuler-economies, sql-lecture-seule |
| `agent-rapport` | Commentaire du rapport hebdomadaire (brouillon) | sql-lecture-seule, preparer-alerte |
| `agent-surveillance` | État de la collecte, note d'incident | sql-lecture-seule, preparer-alerte |

## Workflows
- `rapportHebdo` : indicateurs SQL par département en parallèle, commentaire de l'agent, **pause pour validation humaine**, envoi. Reprise avec `run.resume({ step: 'validation-humaine', resumeData: { approuve: true, relecteur: '...' } })`.
- `surveillanceCollecte` : lit le journal, détecte l'anomalie par règle, et ne fait rédiger la note d'incident par l'agent qu'en cas d'anomalie.

## Garde-fous (PRD, section 5)
Lecture seule (INV-2, garde SQL + transaction `READ ONLY`), validation humaine (INV-1, `requireApproval` et suspension), cloisonnement par entreprise (INV-5, tables clients absentes de la liste autorisée, contexte obligatoire), prix aberrants exclus (INV-3), date et erreur affichées (INV-6, INV-7), pas de conseil d'attente (INV-8), 8 étapes maximum par agent.

## Démarrer
```
cp .env.example .env     # remplir : compte lecture seule, modèle, clé
npm install
npm run typecheck && npm test
npm run dev              # Mastra Studio, en local uniquement
```
L'API REST (INV-9) doit poser `clientId`, `utilisateurId` et `role` dans le `RequestContext` après authentification.

## Ce qui reste à vérifier (non testé de bout en bout)
- Les noms de colonnes de `releve_prix`, `station`, `commune` (`src/mastra/lib/requetes.ts`) et de `prevision` (`lire-previsions.ts`) sont **supposés** : à aligner sur le schéma réel.
- Les champs de l'API des prix (`gazole_prix`, `gazole_maj`, `gazole_rupture_type`, `geom`) sont écrits de mémoire : à tester contre l'API.
- Les workflows et agents n'ont pas été lancés avec un vrai modèle ni une vraie base : seuls les types, la garde SQL, le simulateur et la règle de surveillance sont testés.
- Fournisseur du modèle : à trancher (OQ-2). Réponses attendues du jeu de 20 questions à compléter depuis la base (`eval/questions.json`).
