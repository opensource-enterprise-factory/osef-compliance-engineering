# Plan d'exécution — OSEF Compliance Engineering × Finance & Banking
Version 1.0 proposée — 03/12/2026. Cycle 07/12/2026–03/01/2027, conditionnel. Références : [PR #72 fusionnée](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/72), [spécification des extensions](../labs/extensions-2026-12-03.md), [PR #71](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/71), [backlog central #59](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/59), [backlog historique](../intelligence/2026/watch-013-064-backlog.md). Ce plan orchestre les issues existantes; aucun nouveau Lab/issue, aucune affectation nominative ni exécution confirmée. Les identifiants ING-01–20 sont des postes proposés, pas des personnes identifiées.

## 1. Capacité et arbitrage
Hypothèse initiale : 20 × 6 h × 70 % = 84 h productives/semaine (120 h brutes); 336 h productives sur quatre semaines, dont coordination 33,6 h et équipes techniques 302,4 h. Le coefficient couvre indisponibilités, interruptions et overhead non productif; la revue technique utile est du travail productif. Confirmer les disponibilités réelles (notamment fêtes), compétences, autres projets OSEF et accès. Si 4 h/ingénieur et 50 % productif : 40 h/semaine, 160 h sur quatre semaines avant répartition. Ne pas promettre une date de recette.
Backlog historique #59 = 90 JP (720 h) ; delta extensions PR #72 = 13 JP (104 h) ; total arithmétique historique + delta = 103 JP (824 h), non reste à faire mesuré; hors charge des socles Finance non chiffrée, vérifier la frontière de réemploi inter-dépôts. 27 JP bruts = 14 JP réemploi estimé + 13 JP net. Réemploi signifie périmètre déjà prévu, pas travail achevé. À 84 h/semaine, 824/84 = 9,81 semaines théoriques si tout reste à faire et capacité entièrement dédiée; pas échéance contractuelle. Le cycle 4 semaines vise les extensions et prérequis prioritaires, pas les 90 JP entiers. Les charges d'appui #63/#67/#69/#110/#113 ne sont pas recomptées dans le delta. Ne pas soustraire le réemploi des socles encore nécessaires. Reste à faire = travaux non terminés estimés par propriétaire après lecture des PR/preuves; comparer à capacité par compétence et semaine. Les jalons NIST/BEAC historiques restent prioritaires selon #59 et arbitrage du Program Lead; toute échéance juridique doit être revérifiée. Revue juridique/DPO externe à confirmer, non incluse par défaut dans les 20 ingénieurs.
 
| Équipe | Effectif | Capacité productive hebdo | Capacité 4 semaines | Delta net | Solde théorique pour socles/autres travaux |
|---|---:|---:|---:|---:|---:|
| A Digital Identity & KYC | 5 | 21 h | 84 h | 44 h | 40 h |
| B Cloud & Policy | 4 | 16,8 h | 67,2 h | 12 h | 55,2 h |
| C Evidence & Reliability | 3 | 12,6 h | 50,4 h | 8 h | 42,4 h |
| D GRC & Supply Chain | 3 | 12,6 h | 50,4 h | 24 h | 26,4 h |
| E AI & KYB | 3 | 12,6 h | 50,4 h | 16 h | 34,4 h |
| Coordination transverse | 2 | 8,4 h | 33,6 h | 0 h | 33,6 h |
| Total | 20 | 84 h | 336 h | 104 h | 232 h |

Solde non alloué ≠ marge garantie; dépend des socles, autres priorités et congés. Coordination non facturée une seconde fois dans les extensions. Revue indépendante comprise dans estimations techniques.

## 2. Affectations proposées
| Poste | Équipe | Métier / profil | Responsabilité et rattachement | Livrable individuel |
|---|---|---|---|---|
| ING-01 | Transverse | ADVISE/Program Lead | #59, arbitrage et capacité | Tableau d'avancement, décisions et risques |
| ING-02 | Transverse | ADVISE/BUILD Enterprise Architect | normes, qualité, revue inter-équipes | ADR, checklists, recette indépendante |
| ING-03 | A | ADVISE KYC Solution Engineer | #135 L0.a/L4.a, appui juriste/DPO | Matrice 10 critères et mappings |
| ING-04 | A | BUILD Identity Engineer | #135 L2.a/L3.a, #113 | Versions.lock, émetteur qualifié |
| ING-05 | A | BUILD Identity Engineer | #135 L3.a/L7.a | Wallet et deux vérificateurs, K01–K10 |
| ING-06 | A | BUILD Backend Engineer | #135 L5.a/L5.b | Contrat API/événements et oracle |
| ING-07 | A | BUILD Integration Engineer | #135 L5.b/L6.a | Rejeu idempotent, rapport 100 sessions |
| ING-08 | B | BUILD Cloud Security Engineer | #65 CLD-03.a/CLD-04.a | Baseline et couverture |
| ING-09 | B | BUILD Policy Engineer | #62 / #135 L4.a | Politiques Rego réutilisables |
| ING-10 | B | BUILD DevSecOps Engineer | #65 CLD-03.b, CI partagée | Pipeline PR, résultats JUnit |
| ING-11 | B | BUILD Cloud Engineer | #65 CLD-03.a/b | Fixtures paginées et comparateur |
| ING-12 | C | OPERATE SRE | #64 EVD-03.a/b | VM et mesure whodata |
| ING-13 | C | BUILD Evidence Engineer | #64 EVD-01/02/04 | Schéma, provenance et TSA |
| ING-14 | C | OPERATE Reliability Engineer | #64 EVD-03.a/b | Heartbeat, alertes et reprise |
| ING-15 | D | BUILD GRC Engineer | #66 GRC-03.a/04.a | Workflow de publication/rollback |
| ING-16 | D | BUILD Supply Chain Engineer | #67 SUP-01/02, #66 GRC-02.c | SBOM et preuves fournisseurs |
| ING-17 | D | BUILD Compliance Integration Engineer | #63 OSC-01/02, #66 GRC-02.b/04.b | Catalogue, passeports et mappings |
| ING-18 | E | BUILD AI Engineer | #68 AI-04.a | Assistant local lecture seule |
| ING-19 | E | BUILD Data Engineer | #68 AI-03.a, #110 | 20 dossiers et oracle annoté |
| ING-20 | E | BUILD AI Security Engineer | #68 AI-04.b | Tests garde-fous et rapport métriques |

Pilotes proposés : A ING-03 (avec ING-04 technique), B ING-08, C ING-12, D ING-15, E ING-18. Revue croisée proposée : A par B/C, B par C, C par B, D par C/A, E par A/B; ING-02 arbitre indépendance, aucun auteur ne valide seul son travail. Un juriste habilité et DPO valident les aspects relevant de leur compétence; disponibilité et mandat à confirmer. Les pilotes ne sont pas des assignees GitHub automatiques.

## 3. Extensions, charges et dépendances
| Extension | Propriétaire unique | Brut JP | Réemploi JP | Net JP | Dépendances principales | Recette cible |
|---|---|---:|---:|---:|---|---|---|
| EXT-KYC-ASSURANCE | A, [Finance #135](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135) | 3 | 1,5 | 1,5 | REP-01 #69, OSC-01/02 #63, L1, OPA #62, juriste | 10 critères, 20 tests, aucune acceptation silencieuse |
| EXT-KYC-INTEROP | A, #135 | 5 | 3 | 2 | L2 #113, SUP-01 #67, L3/L4, SUP-02 | Deux vérificateurs, K01–K10, aucune fuite |
| EXT-KYC-RECON | A, #135 | 3 | 1 | 2 | L1 #110, EVD-01 #64, L3 et L5.a | 100 sessions, 0 perte silencieuse/effet doublé, détection cible ≤5 min |
| EXT-CLOUD-COVERAGE | B, [#65](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/65) | 3 | 1,5 | 1,5 | CLD-01, LAB-004, CLD-03/04 | 20 fixtures, couverture explicite, 0 faux PASS silencieux |
| EXT-EVD-HEARTBEAT | C, [#64](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/64) | 3 | 2 | 1 | LAB-005, EVD-01/03/04 | 10 événements, alerte interruption simulée ≤5 min |
| EXT-GRC-VERSION | D, [#66](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/66) | 2 | 1 | 1 | GRC-01, OSC-02, GRC-03/04 | 3 versions, 12 scénarios partagés, 0 remplacement silencieux |
| EXT-TPRM-PASSPORT | D, #66 | 4 | 2 | 2 | OSC-02, SUP-02 #67, EVD-02 #64, GRC-02/04 | 3 dossiers, 20 contrôles, aucune fuite |
| EXT-KYB-AGENT | E, [#68](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/68) | 4 | 2 | 2 | #110, AI-02/03/04, OSC-02, LAB-007 | 20 dossiers, 100% décisions sensibles humaines, abstention hors corpus |
| Total | 5 propriétaires | 27 | 14 | 13 | | |

Appuis : [#63](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/63) OSCAL, [#67](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/67) SBOM/versions, [#69](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/69) juridique/reporting, [Finance #110](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/110) corpus et workflow, [Finance #113](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/113) sélection pile. Le lot #62 reste socle Policy, aucun delta ajouté ici. Consulter les sous-tâches actualisées dans les issues, ne pas les recopier comme nouvelles issues. Les tests KYC et KYB ne présument pas accès aux registres réels ni acceptabilité juridique.
 
## 4. Planning conditionnel et allocation du delta
| Équipe | S1 7–13 déc. | S2 14–20 déc. | S3 21–27 déc. | S4 28 déc.–3 jan. | Total h net |
|---|---:|---:|---:|---:|---:|
| A | 10 | 14 | 14 | 6 | 44 |
| B | 6 | 6 | 0 | 0 | 12 |
| C | 2 | 6 | 0 | 0 | 8 |
| D | 2 | 6 | 10 | 6 | 24 |
| E | 4 | 4 | 4 | 4 | 16 |
| Total | 24 | 36 | 28 | 16 | 104 |

Allocation indicative du delta uniquement; temps d'appui et socles en sus selon reste à faire, à affecter dans solde de capacité; fêtes = replanification si disponibilité insuffisante. Aucun dépassement de capacité équipe sur les seuls deltas dans ce scénario. S4 ne doit pas servir à masquer tests non exécutés.

| Équipe | S1 — préflight | S2 — construction | S3 — intégration | S4 — restitution |
|---|---|---|---|---|
| A | Matrice juridique initiale, Inji tags/licences/ADR | Émission/présentation si pile qualifiée, contrat events | Deux vérificateurs et réconciliation, sécurité | Rapport K01–K10 et 100 sessions |
| B | Baseline Prowler, fixtures/oracle, OPA | Pagination S3/API Gateway V2, MANUAL/UNKNOWN | Appui inter-équipes et régressions | Rapport couverture et revue croisée |
| C | Contrat preuve, VM et événement témoin | Heartbeat, perte/reprise simulée | TSA et preuves partagées si EVD-02 disponible | Rapport fiabilité et revue |
| D | OSCAL catalogue, version/édition CISO, SBOM | Workflow versions, 3 fournisseurs et 20 contrôles | Passeports, preuves horodatées et RBAC | Dossier GRC, exceptions et recette |
| E | Corpus et oracle, qualification modèle | Agent lecture seule et règles | Tests sécurité, homonymes, hors corpus | Rapport précision/rappel/citations et analyste |
| Transverse | Capacité réelle, propriétaires, priorités NIST/BEAC | Revue intégration et blocages | Revue risques et écarts, disponibilité fêtes | Recette indépendante, bilan heures, décisions |

Jalons :
- S1 : DoR par extension, versions/licences/fixtures/accès et état des socles; si absent, BLOCKED, plan de résolution et responsable.
- S2 : premières exécutions reproductibles sur périmètres prêts, PR et artefacts; pas de déclaration de réussite sans preuve.
- S3 : extensions prêtes pour recette ou BLOCKED avec justification.
- S4 : GO/NO-GO/BLOCKED par extension, preuves et rapport; aucune certification. Clôturer uniquement critères satisfaits et revus.

## 5. Dépendances et chemins potentiellement critiques
```mermaid
flowchart TD
  Q["Préflight et capacité"] --> O["OSC-01/02 et POL"]
  Q --> L["L2 / #113 / SUP-01"]
  Q --> C["CLD-01"]
  O --> A["KYC Assurance L0/L4 + REP-01 + revue juridique"]
  L --> I["Inji L3/L7"]
  A --> I
  Q --> K["#110 / L1 corpus"]
  K --> R["Réconciliation L5/L6"]
  I --> R
  O --> E["EVD-01"]
  E --> R
  E --> H["Heartbeat EVD-03"]
  E --> T["TSA EVD-02"]
  L --> S["SUP-02 SBOM"]
  O --> G["GRC Version"]
  O --> P["Vendor Passport"]
  T --> P
  S --> P
  C --> V["Cloud Coverage"]
  K --> Y["KYB Agent AI-02/03/04"]
  O --> Y
  R --> Z["Recette indépendante"]
  H --> Z
  V --> Z
  G --> Z
  P --> Z
  Y --> Z
```
Vue de coordination, pas calcul CPM. La revue juridique bloque uniquement les conclusions d'acceptabilité dépendantes, pas les tests cryptographiques isolés. KYC Assurance et Inji peuvent démarrer en parallèle pour leurs travaux indépendants; la recette intégrée dépend des politiques L4. Deux chaînes sensibles : qualification Inji → L3/L4 → L5/L6 → recette; OSCAL → EVD-02/SUP-02 → passeport → recette. Durées réelles des socles et disponibilité juriste inconnues; chemin critique exact et marges à calculer après estimation restante. Aucun accès réseau ni données réelles.

## 6. Cadence et gouvernance
GMT : lundi 20h–20h30 plan, mardi 20h–21h30 ingénierie, jeudi 20h–21h30 intégration, samedi 9h–11h réalisation/revue, dimanche 18h–18h30 mise à jour = 6 h brutes. Bénin GMT+1. Horaires proposés, présence non confirmée. Travail asynchrone par PR, revue croisée, aucune action manuelle serveur; Ansible/IaC ou automatisation versionnée après revue. Les modifications de code/config passent exclusivement par PR; suivi des issues via GitHub. Ne pas publier secrets, PII ou rapports sensibles. Réutiliser socles, fixtures, schémas et pipelines; les commandes make preflight/up/test/report/down sont des cibles à implémenter si absentes, pas déjà disponibles. Versions/digests/licences, oracle indépendant et rapports attendus/réels, rollback/teardown; contribution upstream uniquement après reproduction et revue, aucune soumission externe présumée. Les décisions métiers à risque restent humaines. Séparer état d'exécution NOT_RUN/BLOCKED de PASS/FAIL/UNKNOWN/ERROR.

## 7. Indicateurs hebdomadaires
| Indicateur | Définition / preuve | Cible fin cycle |
|---|---|---:|
| Responsables confirmés | extensions avec pilote accepté et relecteur distinct /8 | 8/8 |
| Environnements reproductibles | préflight + déploiement depuis clone propre /8 (un socle peut servir plusieurs extensions) | 8/8 |
| Extensions testées | rapports d'exécution horodatés /8 | 8/8 |
| Recettes indépendantes | preuves revues, critères satisfaits /8 | 8/8 |
| Dossiers KYB évalués | dossiers synthétiques revus /20 | 20 |
| Sessions KYC réconciliées | sessions uniques comptabilisées ou écart explicite /100 | 100 |
| Passeports fournisseurs | dossiers synthétiques validés /3 | 3 |
| Couverture | résultats concluants / contrôles attendus; UNKNOWN/ERROR séparés | 100% expliquée, aucun faux PASS |
| Charge | heures réelles par tâche, reste à faire, delta vs 13 JP | suivi hebdo |
| PR et blocages | liens PR, âge blocage, propriétaire, date prochaine décision | tous tracés |

Cibles et non résultats; baseline à relever S1, aucun progrès technique supposé. Couverture et réussite distinctes, aucun seuil juridique automatique. Indicateurs à renseigner chaque dimanche dans les issues; ne pas compter deux fois une preuve mutualisée.
 
Modèle de bilan (par équipe) : semaine, capacité confirmée h, charge réelle h (socle/delta distincts), reste h, sous-tâches terminées avec PR/preuves, tests attendus/exécutés/PASS/FAIL/UNKNOWN/ERROR, blocages et durée, handoff attendu, prochain livrable, décision GO/NO-GO/BLOCKED. ING-01 consolide #59; ING-02 vérifie qualité et non-duplication.
 
## 8. Décisions avant démarrage
- [ ] Recueillir disponibilité et choix d'affectation des 20 ingénieurs; confirmer compétences et conflits de charge.
- [ ] Confirmer juriste/DPO et accès sandbox, budget, licences, sources et versions; aucun accès réel.
- [ ] Estimer reste à faire des socles #62–69, Finance #110/#113/#135, vérifier les travaux déjà réalisés par preuves, décider quels socles sont prioritaires.
- [ ] Affecter pilotes/relecteurs sans doublons, valider capacité par semaine, ajuster calendrier fêtes et arbitrer échéances BEAC/NIST.
- [ ] Approuver plan par PR; lancer travaux uniquement après DoR et review.
