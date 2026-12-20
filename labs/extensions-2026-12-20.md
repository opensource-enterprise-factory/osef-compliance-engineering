# Extensions des Labs — OSEF RegTech & Compliance Engineering — 20/12/2026

Source canonique : [10 fiches COMP-20261220-01 à -10](../intelligence/2026/12/20-comp-01-10.md), [PR #77 fusionnée](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/77). Relu sur main le 20/12/2026. Statut : PROPOSED / NOT_RUN / NOT_PROGRAMMED. Aucune conformité réglementaire, homologation, vente ni résultat de test revendiqué. Les fiches ont été reconstruites ; les sources datées et leur statut demeurent à recontrôler au preflight, notamment préversions, drafts et entrée en vigueur des textes.

## Anti-doublon et gouvernance
- Socles : [catalogue](README.md), [extensions du 03/12](extensions-2026-12-03.md), [plan PR #72](../governance/execution-plan-pr72-2026-12.md), issues #16/#18/#19/#20/#21, lots #62/#63/#64/#66/#67/#68/#69 et Finance [#110](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/110)/[#135](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135). Aucun nouveau Lab autonome ni nouvelle issue. Les huit blocs ci-dessous sont des deltas documentaires des socles et extensions existants. Aucun identifiant COMP-20261220 trouvé dans les issues cibles lues avant rédaction ; vérifier également tout travail non fusionné avant mise en œuvre.
- PR-only, IaC, sandbox jetable isolée, clés de test, aucun secret ni donnée personnelle réelle, aucune liste de sanctions réelle redistribuée, aucun système national ou portail réglementaire connecté. Qualifier licences code/données, versions, digests, capacités et autorisations. Définir l'oracle indépendant avant tests.
- Livrables communs : README/ADR, versions.lock, fixtures synthétiques, matrice source→contrôle→test→preuve, oracle, résultats attendus/réels séparés, rapport des limites, preuves expurgées et rollback/teardown (cibles make preflight/up/test/report/down à implémenter ou réutiliser). États de recette PASS/FAIL/UNKNOWN/ERROR distincts de NOT_RUN/BLOCKED. Interdire PASS sans preuve ; reproduction par relecteur indépendant.
- Profils, capacités et charges indicatives proposées ; aucun titulaire affecté. Estimation brute de cadrage 17 JP (1 JP = 8 h), à confirmer après mesure des socles. Delta net non estimé ; ne pas additionner à PR #72/#73 ou au budget Finance avant arbitrage. Références croisées sans double comptage.
- Gate : sources/licences/versions et socle validés, périmètre, sandbox et relecteur disponibles, validation humaine pour tout avis juridique ; sinon BLOCKED. Aucun contact externe ni soumission upstream sans autorisation.

## Matrice des 10 WATCH — 8 parcours
| WATCH | Extension/delta | Socle | Propriétaire du travail proposé |
|---|---|---|---|
| 01 | CTI coverage | COMP-LAB-005 #18 / EXT-EVD-HEARTBEAT | #64 EVD-03/04 |
| 02 | Kyverno RC gate | COMP-LAB-003 #16 | #62 POL-01/02/03/04 |
| 03/04 | Recognized Entities et forgery defense | EXT-KYC-ASSURANCE / INTEROP | Finance #135 L2/L4/L5/L7 |
| 05 | XBRL reporting | COMP-LAB-008 #21 | #69 REP-02/03 |
| 06 | Gouvernance IA | COMP-LAB-007 #20 | #68 AI-03/04 |
| 07 | Surveillance externalisée | COMP-LAB-006 #19 ; EXT-TPRM-PASSPORT | #66 GRC-02/04 |
| 08/09 | Graphes AML et dates d'effet pays | KYC-AML-001 / EXT-GRC-VERSION | Finance #110 |
| 10 | Inclusion et confiance | KYC-AML-001 et Lab fédérateur | Finance #135 L7 |

## 1. Delta CTI coverage — COMP-20261220-01
- Parent canonique : #18, #64 EVD-03/04, EXT-EVD-HEARTBEAT ; #67 SUP-01/02 en appui sans charge séparée. P1/L3 ; BUILD Evidence Engineer + OPERATE SOC ; 2 JP bruts (0,5 préparation, 1 tests, 0,5 revue). Réutiliser le collecteur, ne pas créer un second SIEM.
- Architecture : VM Debian 12 isolée ou fixtures inventaire → Wazuh candidat 4.14.5 → preuve CTI → comparateur de la base Debian datée → GRC. 4–8 vCPU/16 Gio indicatifs ; aucun paquet volontairement vulnérable en environnement connecté.
- Source : [issue #42816](https://github.com/wazuh/wazuh/issues/42816), [tracker Debian](https://security-tracker.debian.org/tracker/CVE-2026-10536). Signal communautaire, pas reproduction confirmée.
- Étapes : figer versions et licences ; injecter inventaire curl/libcurl et état attendu issu du tracker ; distinguer non-exposition, écart de couverture et état source inconnu ; exécuter comparaison baseline/candidat si autorisée ; tester source périmée, absence de résultat, reprise et correction ; exporter preuve minimale.
- Recette : 8 cas dont 4 anomalies ; 100% anomalies injectées signalées, zéro PASS silencieux, chronologie et source vérifiables ; reproduction ou non-reproduction explicite. Pas de promesse de correctif upstream. Une analyse anonymisée de #42816 peut être proposée après reproduction.

## 2. Delta Kyverno RC gate — COMP-20261220-02
- Parent #16 ; #62 POL-01/02/03/04, #67 SUP-01/02 ; #39 éventuelle contribution. P1/L3 ; BUILD Policy Engineer + OPERATE SRE ; 2 JP bruts (0,5 préparation, 1 tests, 0,5 revue). Réutiliser cluster kind et règles existantes.
- Architecture : PR Git → pipeline de qualification → kind jetable → Kyverno → résultats et rollback. 4 vCPU/8 Gio indicatifs. [Releases](https://github.com/kyverno/kyverno/releases), [images OCI](https://github.com/kyverno/kyverno/pkgs/container/kyverno/versions). v1.20.1-rc.1 et v1.19.3-rc.1 ne sont pas stables ; cette dernière signale notamment des échecs de tests.
- Étapes : épingler baseline stable/RC, charts et digests ; contrôler signatures/provenance, SBOM, licences ; reproduire tests ciblés (admission, privilèges, mutation, exceptions expirées), comparer refus/erreurs et cluster indisponible ; conserver preuve de retour à la baseline. Aucun déploiement en production.
- Recette : 10 cas partagés POL-02/03 avec baseline, zéro violation attendue acceptée silencieusement ; justifier tout écart, rapport de rollback et GO/NO-GO/BLOCKED. Si tests upstream en échec non expliqués, aucune promotion ; contribution proposée seulement sur cas reproductible.

## 3. Delta trust registry et résistance à la falsification — COMP-20261220-03/04
- Parent [Finance #135](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135), EXT-KYC-ASSURANCE/INTEROP L2/L4/L5/L7 ; appui #63 OSC-02, #67 SUP-01/02. P1/L4 ; BUILD Identity Engineer + Standards/Security + juriste/DPO ; 3 JP bruts (1 ADR, 1 tests, 1 revue). Conserver même wallet et vérificateurs ; ne pas imposer un nouveau standard ni une nouvelle pile.
- Sources : [Recognized Entities](https://www.w3.org/TR/vc-recognized-entities-1.0/) (Candidate Recommendation Snapshot), [Forgery Defense](https://www.w3.org/TR/2026/WD-vc-forgery-defense-1.0-20261217/) (Working Draft). Ne pas supposer implémentation disponible.
- Architecture : registre de confiance fictif → émetteur et wallet existants → vérificateurs B/C → OPA → preuves OSCAL ; pour le mécanisme de témoins, prototype isolé ou oracle/mock explicitement signalé. 8 vCPU/16 Gio indicatifs, PKI jetable.
- Étapes : ADR compatibilité et modèle de menace ; définir liste/autorité/finalité/dates et distinction validité cryptographique, reconnaissance et décision AML ; cas émetteur inconnu, expiré, révoqué, témoin manquant/invalide, indisponibilité, rotation et divergence de vérificateurs ; vérifier journaux minimisés. Aucune donnée/clé réelle, pas de cryptographie maison en production ni assertion de résistance quantique.
- Recette : 12 variantes de K01–K10/S01–S12, aucun credential invalide/inconnu accepté silencieusement, revue humaine et décisions indépendantes ; mock distingué de l'implémentation ; GO/NO-GO/BLOCKED, versions et limites. Tout retour W3C soumis à autorisation.

## 4. Delta XBRL/Regulatory Reporting — COMP-20261220-05
- Parent #21, #69 REP-02/03/04, #63 OSC-02 en appui. P1/L3 ; BUILD Data Engineer + ADVISE reporting ; 2 JP bruts (0,5 mapping, 1 recette, 0,5 revue).
- Source : [collecte LBC/FT CSSF 2027](https://www.cssf.lu/en/2026/12/planned-2027-aml-cft-data-collection/). Comparatif Luxembourg, framework EBA 4.4 annoncé ; aucune soumission ni transposition UEMOA. Les catégories et seuils doivent être vérifiés par juriste.
- Architecture : trois entités fictives → dictionnaire versionné/PostgreSQL → export expérimental → validateur XBRL candidat (Arelle à qualifier) → rapport preuve/erreurs GRC. 4 vCPU/8 Gio indicatifs, taxonomies obtenues légalement et licences contrôlées.
- Étapes : qualifier la taxonomie officielle et l'accessibilité ; isoler formats/périmètres ; produire map champ/source/propriétaire/version/date/contrôle ; générer fixtures, injecter identifiants orphelins, doublons, champ manquant, périmètre/date erronés, incohérences inter-entités ; vérifier rapport de correction. Si taxonomie réelle inaccessible, utiliser schéma fictif explicitement NON conforme.
- Recette : trois entités et 10 tests dont 5 négatifs, zéro erreur silencieuse, traçabilité du champ à la preuve ; aucune conformité XBRL revendiquée sans validation effective et indépendante.

## 5. Delta inventaire et gouvernance IA — COMP-20261220-06
- Parent #20/#19, #68 AI-03/04 ; appui #29 sans modifier offre ni tarifs. P1/L3 ; ADVISE risque IA + BUILD AI/GRC Engineer ; 2 JP bruts (0,5 cadrage, 1 tests, 0,5 revue).
- Source : [CSSF prolongation questionnaire](https://www.cssf.lu/fr/2026/12/questionnaire-sur-lintelligence-artificielle/) (15/01/2027, périmètre CSSF/BCL). Ne pas reproduire ni présumer les champs officiels eDesk non accessibles.
- Architecture : inventaire synthétique → corpus public versionné → contrôles OSCAL/CISO Assistant → rapport de revue. 4–8 vCPU/16 Gio hors inférence.
- Étapes : reprendre les 10 usages fictifs AI-03 ; ajouter modèle/version, finalité, propriétaire, tiers, données, risques, preuves et statut de revue comme champs OSEF proposés ; contrôler données manquantes, modèle retiré, tiers inconnu, propriétaire absent, source contradictoire et hors corpus ; RAG optionnel, réponse sourcée ou abstention, jamais décision réglementaire autonome.
- Recette : 10 usages avec propriétaires ou écart explicite, 10 contrôles négatifs, 5 cas hors corpus abstention/escalade, zéro citation inventée acceptée ; validation indépendante. Aucun accès eDesk et aucun audit client.

## 6. Delta suivi transactionnel externalisé — COMP-20261220-07
- Parent #19/#21, #66 GRC-02/04, EXT-TPRM-PASSPORT (réutiliser 3 fournisseurs et 20 contrôles existants) ; appui #67 SUP-03 et Finance #110. P1/L3 ; BUILD GRC + ADVISE tiers/AML ; 2 JP bruts (0,5 matrice, 1 tests, 0,5 revue).
- Source : [étude CSSF du 17/12/2026](https://www.cssf.lu/fr/Document/externalisation-du-suivi-transactionnel-dans-le-secteur-de-la-gestion-collective/). Étude sectorielle, contenu détaillé non confirmé ; aucune obligation nouvelle inférée.
- Architecture : fournisseur fictif → API sandbox/alertes synthétiques → analyste interne → contrôles GRC/OSCAL → preuves minimisées. 4 vCPU/8 Gio indicatifs.
- Étapes : ajouter rôles et responsabilités, couverture, SLA fictifs, accès aux preuves, sous-traitance, défaillance et plan de sortie à la matrice existante ; tester retard, alerte manquante, erreur de service, changement de fournisseur, refus d'accès et restitution ; distinguer responsabilité interne et service externalisé.
- Recette : 8 scénarios, 100% alertes attendues ou écarts explicites, zéro décision AML sans revue, test de récupération et de continuité documenté. Aucun prestataire réel, SLA contractuel ou conformité annoncés.

