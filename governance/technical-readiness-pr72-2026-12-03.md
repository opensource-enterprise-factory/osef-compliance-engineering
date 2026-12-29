# Matrice de préparation technique — PR #72 / plan PR #73
Audit documentaire et preuves GitHub, 03/12/2026. Instantanés main : [Compliance 8e0756e](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/tree/8e0756eb98d64dac65c40b3c2e643ec3a5c8de53) ; [Finance e2be4a9](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/tree/e2be4a95f01a04f12b24c6de8fdf1384c6b83d86). Source canonique : [extensions](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/blob/main/labs/extensions-2026-12-03.md), [plan](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/blob/main/governance/execution-plan-pr72-2026-12.md), [pilotage #59](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/59). Aucun test technique exécuté dans cet audit; aucune conclusion sur les environnements privés ou travaux locaux non publiés.
 
## 1. Méthode et preuves
Arbres Git récursifs main non tronqués (31 entrées Compliance, 313 Finance), listes des PR (8 et 34), issues et cases de tâches, exécutions Actions (0 et 36), détails du run Common Core. La recherche concerne ces deux dépôts et les artefacts visibles, pas toutes les branches privées, commentaires, logs externes ou autres dépôts. Échelle : D = spécification documentée; I = implémentation versionnée visible; T = test réellement exécuté avec SHA et preuve; R = reproduction indépendante attestée. D n'implique ni I ni T ni R. UNKNOWN = preuve non retrouvée (pas preuve d'absence de travail). BLOCKED = condition DoR non attestée pour démarrer l'intégration; travaux de préflight autorisables. R0–R4 proposé dans Finance PR #103 non adopté ici comme standard final; échelle D/I/T/R de suivi complémentaire.
 
| Preuve | Constat vérifié | Portée / limite |
|---|---|---|
| [PR #60](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/60), [#70](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/70), [#71](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/71) | Fusionnées | Veille et backlog, pas tests |
| [PR #72](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/72) | Fusionnée, un fichier labs/extensions-2026-12-03.md | Spécification |
| [PR #73](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/73) | Fusionnée, un fichier governance/execution-plan-pr72-2026-12.md | Planification |
| [PR #46](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/46) | Ouverte, formation | Pas implémentation ciblée identifiée |
| [Arbre Compliance](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/tree/8e0756eb98d64dac65c40b3c2e643ec3a5c8de53) et [Actions](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/actions) | Catalogue, spécifications et gouvernance; aucun Compose, Rego, scripts, fixtures, Makefile, CI ou résultat technique sur main; 0 exécution Actions recensée | Aucune preuve I/T/R des huit extensions |
| [Finance PR #103](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/pull/103) | Ouverte; audit historique FRAUD-001/002 R2 rapporté, ISO8583 R1; modèle PV | Pas reproduction indépendante ni recette KYC |
| [Finance PR #111](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/pull/111) | Ouverte, veille | Source de réflexion, pas implémentation |
| [Common Core](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/tree/main/labs/common-core) | runner.py, test_runner.py et modèle de preuve visibles | TC-01 hash, TC-02 mock, TC-03 états, TC-04 idempotence, TC-05 sécurité pédagogique, TC-06 timeout |
| [Run 43991122153](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/actions/runs/43991122153) | Succès 17/11, SHA 1bf7bf59f950f29194eea3707580c0ed11dff398; compilation, unittest, démonstration 7 labs success selon jobs | T historique Common Core seulement; revalider SHA actuel et adaptation, aucune preuve R ni KYC |
| [FRAUD-001](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/tree/main/labs/FRAUD-001), [FRAUD-002](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/tree/main/labs/FRAUD-002) | Code, Compose, scripts, tests et certaines preuves visibles | Patterns réutilisables après revue des licences et tests; ne pas transposer résultats fraude au KYC |
| [Finance Actions](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/actions) | 36 runs recensés; un Common Core identifié, aucun run KYC/Inji/KYB ciblé identifié dans la liste | CI documentaire verte ≠ recette métier |
| Finance [#110](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/110), [#113](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/113), [#135](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135) | Ouvertes; respectivement 10, 11, 16 cases non cochées, 0 cochée dans corps; aucun répertoire dédié KYC/identité/Inji identifié sur main | D seulement sur ces parcours, état réel hors GitHub UNKNOWN |
 
## 2. Socles techniques
Les huit issues LAB-001–008 sont ouvertes, décrivent « à réaliser, aucun résultat acquis », 15 cases non cochées chacune, aucune cochée. Les lots #62–69 sont ouverts, 45 cases non cochées au total, 0 cochée dans corps (4+4+6+7+9+4+7+4=45, inclut extensions). Ces compteurs sont indicatifs, pas une mesure de progression pondérée.
| Socle | Issue / lot | État observé | Preuve minimale de levée | Pilote proposé |
|---|---|---|---|---|
| LAB-001 OSCAL/Trestle | [#14](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/14), [#63](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/63) OSC-01/02 | D, pas I/T/R | versions.lock, catalogue fictif XML/JSON, validation positive/négative et rapport | ING-17 |
| LAB-002 OPA | [#15](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/15), [#62](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/62) POL-01/02/03 | D | Rego, fixtures, opa test, aucun PASS si erreur | ING-09 |
| LAB-003 Kyverno | [#16](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/16), #62 | D | kind, politiques et preuve admission/erreur | ING-10 |
| LAB-004 Prowler | [#17](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/17), [#65](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/65) CLD-01/03/04 | D | baseline mock, licence, oracle, tests; cloud réel seulement autorisé | ING-08 |
| LAB-005 preuves | [#18](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/18), [#64](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/64) EVD-01/02/03/04 | D | VM jetable, collecteur, TSA locale, preuve intégrité et reprise | ING-12/13 |
| LAB-006 GRC | [#19](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/19), [#66](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/66) GRC-01/02/03/04 | D | Compose, édition/licence, sauvegarde restaurée, API/RBAC | ING-15 |
| LAB-007 IA | [#20](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/20), [#68](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/68) AI-01/02/03/04 | D | modèle et corpus autorisés, oracle, citations et abstention | ING-18/19 |
| LAB-008 intégration | [#21](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/21), #63–67 | D | contrats et connecteurs vérifiés, pipeline de preuve, 10 contrôles liés | ING-02/17 |
| KYC/AML + identité | Finance #110/#113/#135 | D; Common Core I/T historique séparé | corpus, ADR pile unique, preuve émission/présentation, revue juridique | ING-03–07 |
| Supply / reporting | [#67](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/67), [#69](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/69) | D | SBOM, sources et matrice juridique datée | ING-16/03 |
 
## 3. Matrice des huit extensions
D=oui pour toutes, I/T/R non retrouvés dans le périmètre. Aucun GO de recette. Toutes BLOCKED pour intégration complète tant que les gates ci-dessous ne sont pas levés. Autoriser préflight et tâches indépendantes après attribution et sandbox approuvée. 
| Extension / propriétaire | Blocage DoR spécifique | Travail restant non attesté (réutiliser tâches existantes) | Preuve de sortie | Net JP prévisionnel restant non déduit |
|---|---|---|---|---:|
| KYC-ASSURANCE / Finance #135, A | REP-01, OSC-01/02, POL, L1, juriste/DPO; WATCH-098 P | L0.a matrice, L4.a OPA/oracle et revue | 10 critères, 20 tests, décisions sensibles humaines; juridique BLOCKED si non établi | 1,5 |
| KYC-INTEROP / Finance #135, A | L2/#113, SUP-01, versions/licences/formats Inji, sandbox, L3/L4 | L2.a ADR/lock, L3.a deux vérificateurs, L7.a K01–K10/SBOM | Deux vérificateurs, sécurité, compatibilité ou BLOCKED; tests crypto séparés du droit | 2 |
| KYC-RECON / Finance #135, A | #110/L1, EVD-01, L3, schéma événements | L5.a contrat/oracle, L5.b rejeu et incidents, L6.a rapport | 100 sessions, 0 perte silencieuse/double effet, écarts détectés, cible ≤5 min | 2 |
| KYB-AGENT / #68, E | #110 corpus, LAB-007, AI-02/03/04, OSC-02, modèle/licences | AI-03.a 20 dossiers, AI-04.a assistant isolé, AI-04.b revue | 20 dossiers, aucune citation inventée acceptée, abstention, 100% décisions sensibles humaines | 2 |
| CLOUD-COVERAGE / #65, B | LAB-004, CLD-01, version Prowler, mocks | CLD-03.a/b pagination et oracle, CLD-04.a comparaison | 20 fixtures, lacunes explicites, 0 PASS silencieux | 1,5 |
| EVD-HEARTBEAT / #64, C | LAB-005, EVD-01, VM/auditd/Wazuh qualifiés | EVD-03.a/b événement témoin, interruption simulée et reprise | 10 événements, alerte ≤5 min, aucun PASS sans preuve | 1 |
| GRC-VERSION / #66, D | LAB-006, GRC-01, OSC-02, POL-03 pour GRC-03 | GRC-03.a versions/rôles, GRC-04.a export/restauration | 3 versions, 12 scénarios partagés, aucun remplacement silencieux | 1 |
| TPRM-PASSPORT / #66, D | LAB-008 périmètre utile, OSC-02, SUP-02, EVD-02, GRC-02/04 | GRC-02.b/c 3 fournisseurs/20 contrôles/provenance, GRC-04.b exceptions/sortie | 3 dossiers, 20 contrôles, détection altération/expiration, aucune fuite | 2 |
| Total | | 8 extensions non attestées techniquement | 0/8 recette vérifiée | 13 |
 
## 4. Reste à faire : distinction charge et preuve
27 JP bruts (216 h) = 14 JP de réemploi de périmètre déjà prévu (112 h) + 13 JP nets (104 h). Aucun élément T/R trouvé pour les extensions, donc aucune déduction d'avancement justifiée; conserver les 104 h nettes comme estimation non réduite, PAS mesure exacte du reste à faire réel. Les 112 h réemployées restent potentiellement à exécuter dans les socles; ne pas les additionner une deuxième fois au backlog. Charge historique #59 90 JP (720 h), total arithmétique 103 JP (824 h), hors socles Finance non chiffrés. Aucun élément permettant de quantifier exactement le reste à faire réel, notamment tâches hors GitHub. Les 8 durées pédagogiques de LAB-001–008 ne s'additionnent pas automatiquement aux lots d'exécution.
 
### Prérequis historiques prioritaires (estimations issues, pas nouvelles charges)
| Tâches déjà budgétées | JP | Rôle / limite |
|---|---:|---|
| OSC-01/02 | 5 | catalogue et validation communs |
| POL-01/02/03 | 9 | OPA/Kyverno, politiques fiables |
| CLD-01/03/04 (+ CLD-02 dépendance de CLD-04) | 9 | lot cloud complet |
| EVD-01/02/03/04 | 10 | preuves, TSA, heartbeat et revue |
| GRC-01/02/03/04 | 10 | versions, RBAC, preuve et revue |
| SUP-01/02 | 5 | versions, SBOM; SUP-03/04 selon périmètre passeport |
| AI-01/02/03/04 | 10 | dépendances historiques IA, inclut priorités consultations à revérifier |
| REP-01/02 | 5 | source et modèle; REP-02 selon portée |
| Total enveloppe historique indicative sélectionnée | 63 | 504 h, sous-ensemble des 90 JP, non ajouté à 90 JP; affiner tâches et réemploi avant engagement |
 
Scénario prudent si ces 63 JP restent intégralement à faire : 63 + 13 = 76 JP (608 h), hors socles Finance non chiffrés et autres priorités. À 84 h/semaine, 7,24 semaines théoriques, plus contraintes de compétences; 4 semaines (336 h) insuffisantes pour ce scénario. Ce n'est pas une prévision certaine ni un minimum absolu; le sous-ensemble est une enveloppe de tâches complètes, certaines peuvent être réduites au besoin minimal. La répartition par équipe de PR #73 doit être recalée après preuve de disponibilité, socles, jalons externes et charge restante. Ne pas engager les huit extensions simultanément.
 
## 5. Gates de démarrage et ordre proposé (sans nouvelle issue)
| Gate | Responsable proposé | Dépendance | Preuve pour lever |
|---|---|---|---|
| G0 capacité/gouvernance | ING-01/02 | #59, plan #73 | 20 disponibilités, pilotes/relecteurs, sandbox, accès/budget, priorités et juriste/DPO |
| G1 versions/CI/fixtures | ING-10/17/09 | #14/#15/#63/#62 | versions.lock, CI de tests, oracle, catalogue et règles minimales |
| G2 Cloud + Evidence | ING-08/12/13 | G1, #65/#64 | baseline Prowler mock, VM Wazuh, schéma preuve; TSA séparée |
| G3 identité et corpus | ING-03/04/19 | G0/G1, Finance #110/#113/#135, #67/#69 | corpus fictif, ADR/licences, versions et compatibilité, revue juridique pour acceptabilité |
| G4 intégration | ING-07/15/18 | G2/G3, GRC-01/02, SUP-02, EVD-02, AI-02 | tests de flux, GRC et agent; pas de déploiement réel |
| G5 recette | ING-02 + relecteurs distincts | preuves de chaque extension | clone propre, SHA, logs expurgés, résultats attendus/réels, rollback, décision |
 
Ordre : lancer G0 puis G1 et travaux indépendants G2/G3 en parallèle selon capacité. Ne pas attendre revue juridique pour tests cryptographiques isolés, mais bloquer toute conclusion d'acceptabilité non validée. Chaînes sensibles : L2 → L3/L4 → L5/L6 → G5; OSC-01/02 → EVD-02/SUP-02 → GRC-02/04 → passeport → G5. Pas de CPM exact sans durées actualisées. Priorité initiale : socle OSCAL/OPA, Prowler mock et preuve Wazuh; arbitrage des échéances BEAC/NIST avec #59. 
## 6. Registre de preuve à renseigner avant démarrage
| Champ | Valeur à fournir par pilote |
|---|---|
| Issue/tâche/extension | identifiant existant, aucun doublon |
| SHA / PR / run | lien exact et date UTC, version/digest/licence |
| État D/I/T/R | preuve positive ou UNKNOWN, aucun auto-PASS |
| Tests | attendu, réel, code retour, logs expurgés, oracle |
| Charge | heures déjà réalisées attestées, reste estimé, réemploi et delta séparés |
| Blocage | dépendance, propriétaire, prochaine décision, accès et capacité |
| Revue | relecteur distinct, reproduction, rollback et décision GO/NO-GO/BLOCKED |
 
Les six champs d'exécution ne sont pas préremplis avec des résultats fictifs. ING-01 consolide #59; ING-02 contrôle preuves. Actualiser hebdomadairement, réestimer après G0/G1. Aucun changement serveur manuel, aucune donnée réelle, aucune contribution upstream sans reproduction/revue. 
