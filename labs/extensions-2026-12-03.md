# Extensions de Labs — veille OSEF 03/12/2026

Source canonique : [PR #71](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/71), [registre WATCH-095–116](../intelligence/2026/12/03-watch-095-116.md). Statut : conception, non exécutée. Aucun nouveau Lab autonome, aucune homologation revendiquée. Les lots existants ont été lus : #63–68, et Finance #110/#113/#135. Les huit identifiants EXT reprennent exactement le briefing. Aucun changement manuel de serveur, tout déploiement par PR revue et IaC. Données fictives exclusivement, secrets hors Git, aucune API réelle ni données de production. Les versions et digests seront qualifiés avant exécution; aucune compatibilité présumée.

## Socle commun de reproduction
- Créer une branche de travail par lot existant; réutiliser son répertoire, son environnement Compose/VM et ses fixtures; pas de fork de lab. Ajouter un sous-dossier tests par identifiant EXT si absent.
- Livrer README, ADR, versions.lock (URL/tag/commit/digest/licence), compose.yaml ou IaC, fixtures, oracle.json, scripts de test, results.json, journal UTC, rapport et teardown. Épingler dépendances et vérifier avis officiels. Aucun tag latest.
- Contrat de recette : make preflight (versions, capacité, licences, isolation), make up, make test (pytest -q --junitxml=artifacts/junit.xml si applicable), make report, make down. Ces cibles sont à implémenter, pas des commandes déjà disponibles. Environnement non qualifié = BLOCKED. Exécuter sur sandbox jetable, conserver stdout/stderr expurgés et checksums, jamais de pièces KYC réelles.
- Statuts d'évaluation PASS/FAIL/UNKNOWN/ERROR distincts de statut de réalisation NOT_RUN/BLOCKED. Un résultat attendu n'est pas un résultat obtenu. Critères de couverture = concluants/attendus, conformité démontrée = PASS/attendus. Relecteur distinct reproduit depuis clone propre. Nettoyage des volumes et clés de test après revue.
- Charge brute 27 JP (216 h) incluant réemploi; delta net NON ESTIMÉ avant revue des tâches réellement terminées. Ne pas additionner aux 90 JP historiques. Profils proposés, aucun titulaire assigné.

## EXT-KYC-ASSURANCE — Acceptation réglementaire des attestations numériques
- Difficulté : L3–L4 ; charge brute 3 JP ; priorité P1 ; statut NOT_RUN.
- Sources : WATCH-097/098/099/100/115 dans registre PR #71. Parent : COMP-LAB-001/002 ; https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135 (L0/L4) ; #63/#69.
- Profil : Juriste/DPO ADVISE + BUILD Standards Engineer.
- Architecture : Sources juridiques versionnées → catalogue OSCAL → OPA → décision humaine → preuve minimisée.
- Justification : OSCAL structure les exigences; OPA sépare politique et décision; pytest automatise les cas.
- Prérequis : 2 vCPU, 4 Gio, Python, Git, OPA et Trestle épinglés; corpus FinCEN/BCEAO/GAFI autorisé; revue juridique requise.
- Procédure détaillée :
1. Recenser dix critères avec juridiction, article, version, date et statut juridique; isoler WATCH-098 partiel.
2. Construire fixtures de dix attestations fictives, oracle attendu indépendant.
3. Mapper contrôles OSCAL à règles Rego; distinguer signature valide, acceptabilité documentaire et décision AML.
4. Évaluer dates, émetteurs, statut, audience, preuve manquante et accès refusé; journaliser motif.
5. Faire relire les mappings par juriste et tester par second ingénieur.
- Critères de validation : 20 tests, 10 critères sourcés, 0 acceptation silencieuse de preuve invalide ou inconnue, 100% décisions sensibles orientées revue humaine; juridiction non confirmée = BLOCKED.
- Ventilation charge : 1 JP cadrage + 1 JP fixtures/politiques + 1 JP recette/revue.
- Anti-doublon : Réutiliser L0/L4 et OSC-01/02; delta seulement matrice comparative et tests spécifiques.
- Livrables : socle commun + matrice de tests avec ID, oracle, résultat, preuve, version, auteur et revue; décision GO/NO-GO/BLOCKED.

## EXT-KYC-INTEROP — Qualification Inji et interopérabilité des wallets
- Difficulté : L4 ; charge brute 5 JP ; priorité P1 ; statut NOT_RUN.
- Sources : WATCH-097/099/100/110 dans registre PR #71. Parent : https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135 (L2/L3/L7), https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/113 ; #63/#67.
- Profil : BUILD Identity Engineer + architecte sécurité.
- Architecture : Émetteur fictif → wallet → vérificateurs B/C séparés → journal de preuves; registre de confiance et statut.
- Justification : Inji candidat pour émission, présentation, vérification; OpenID4VCI/VP pour interfaces; Docker pour isolation; pytest pour tests.
- Prérequis : 8 vCPU, 16–24 Gio, 80 Gio disque indicatifs; PKI locale, Docker Compose, OIDC, appareil/émulateur de test si nécessaire; compatibilité/licences à vérifier.
- Procédure détaillée :
1. Examiner tags RC Inji et notes; consigner SHA, digests, licences par composant/dépendance et formats supportés dans versions.lock.
2. Comparer avec matrice #113; ADR choix d'une pile; si incompatible, BLOCKED plutôt que bricolage.
3. Déployer par Compose/PR, clés jetables, réseau isolé, deux vérificateurs aux politiques distinctes.
4. Émettre attestations synthétiques et présenter avec nonce/audience; tester signature, expiration, statut, rejeu, divulgation minimale si supportée.
5. Tester indisponibilité, rotation et refus de confiance; produire SBOM, latences et teardown.
- Critères de validation : Deux vérificateurs, 10 scénarios K01–K10 du lab parent, aucun secret ou attribut superflu dans logs, aucun rejet silencieux non expliqué; reproduction indépendante; compatibilité réelle ou BLOCKED motivé.
- Ventilation charge : 1 JP qualification + 2 JP intégration + 1 JP sécurité + 1 JP revue.
- Anti-doublon : Réutiliser L2/L3/L7 et #113, aucun second démonstrateur identité.
- Livrables : socle commun + matrice de tests avec ID, oracle, résultat, preuve, version, auteur et revue; décision GO/NO-GO/BLOCKED.

## EXT-KYC-RECON — KYC Event & Decision Reconciliation
- Difficulté : L3 ; charge brute 3 JP ; priorité P1 ; statut NOT_RUN.
- Sources : WATCH-103/110 dans registre PR #71. Parent : https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/110, https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135 (L5/L6) ; #64.
- Profil : BUILD API Engineer + OPERATE SRE.
- Architecture : Fournisseur simulé → API FastAPI → NATS JetStream → PostgreSQL décisions → réconciliateur → alertes.
- Justification : FastAPI fournit contrat; NATS persistance/rejeu; PostgreSQL source de vérité; pytest injection de défauts.
- Prérequis : 4 vCPU, 8 Gio; Docker, Python, SQL, événements; 100 sessions fictives, horloge UTC.
- Procédure détaillée :
1. Définir schémas session_id, event_id, sequence, decision_version, timestamp; registre attendu indépendant.
2. Générer 100 sessions et événements ordonnés; stocker état et journal append-only logique.
3. Injecter doublons, pertes, retard, désordre, interruption et interface périmée.
4. Réconcilier API/flux/vue par identifiants et versions, rejouer idempotemment; aucune décision automatique en cas d'écart.
5. Mesurer temps détection/résolution et exporter preuves expurgées.
- Critères de validation : 100 sessions comptabilisées ou anomalie explicite, 0 perte silencieuse, 0 double effet métier, 100% écarts injectés détectés; cible détection 5 min en lab.
- Ventilation charge : 0,5 JP contrat + 1,5 JP tests + 1 JP revue.
- Anti-doublon : Réutiliser L5/L6 et EVD-01/03; pas de deuxième workflow KYC.
- Livrables : socle commun + matrice de tests avec ID, oracle, résultat, preuve, version, auteur et revue; décision GO/NO-GO/BLOCKED.

## EXT-KYB-AGENT — Agent d'investigation KYB avec preuves
- Difficulté : L4 ; charge brute 4 JP ; priorité P1 ; statut NOT_RUN.
- Sources : WATCH-101/102/113/115 dans registre PR #71. Parent : https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/110 ; #68 AI-03/04 ; COMP-LAB-007.
- Profil : BUILD AI Engineer + analyste AML ADVISE.
- Architecture : Corpus fictif → rapprochement Yente optionnel → RAG isolé → règles OPA → analyste → dossier audit.
- Justification : Yente candidat pour rapprochement; modèle ouvert local pour synthèse; OPA garde-fous; sources synthétiques évitent droits de données réelles.
- Prérequis : 8 vCPU, 16 Gio hors accélération; modèle local à qualifier; 20 dossiers synthétiques et oracle; aucun accès Internet agent ni liste réelle.
- Procédure détaillée :
1. Générer sociétés, UBO, homonymes, liens et alertes fictives; qualifier licences code/données séparément.
2. Définir jeux train/test distincts si nécessaire, oracle annoté et cas sans preuve.
3. Configurer rapprochement déterministe puis assistant lecture seule avec citations ID source; abstention hors corpus.
4. Tester homonymes, données contradictoires, injection textuelle, accès interdit, absence de preuve et révocation.
5. Revue humaine de chaque dossier; mesurer précision/rappel sur corpus et erreurs de citations.
- Critères de validation : 20 dossiers, 100% décisions sensibles humaines, 0 citation inventée acceptée, 0 accès interdit, tous cas hors corpus abstention ou escalade; métriques et limites publiées.
- Ventilation charge : 1 JP corpus + 1,5 JP intégration + 1 JP tests + 0,5 JP revue.
- Anti-doublon : Réutiliser #110 et AI-04, pas de nouveau moteur AML ni de liste de sanctions.
- Livrables : socle commun + matrice de tests avec ID, oracle, résultat, preuve, version, auteur et revue; décision GO/NO-GO/BLOCKED.

## EXT-CLOUD-COVERAGE — Cloud Inventory Completeness
- Difficulté : L3 ; charge brute 3 JP ; priorité P1 ; statut NOT_RUN.
- Sources : WATCH-104/107 dans registre PR #71. Parent : COMP-LAB-004 ; #65 CLD-01/03/04.
- Profil : BUILD Cloud Security Engineer.
- Architecture : Fixtures AWS → mocks boto3/moto → Prowler → comparateur oracle → rapport couverture.
- Justification : Mocks évitent accès cloud réel; Prowler contrôle; pytest vérifie pagination et résultats.
- Prérequis : 4 vCPU, 8 Gio, Python, git, Prowler version/commit épinglé, aucun identifiant AWS réel.
- Procédure détaillée :
1. Lire #13647/#13648/#13651 et PR liées, relever statut et versions.
2. Créer fixtures deux pages S3 access points et stages API Gateway V2, politique Allow/NotPrincipal, token répété, refus accès.
3. Exécuter tests upstream ciblés et oracle inventaire indépendant; enregistrer baseline.
4. Si autorisé, comparer commit candidat isolé sans présumer release; distinguer MANUAL natif et UNKNOWN normalisé.
5. Rapport attendu/observé, couverture, faux PASS, nettoyage.
- Critères de validation : 100% ressources attendues présentes ou lacunes explicites; 0 PASS silencieux pour inventaire incomplet; 20 fixtures réutilisant CLD-03; comparaison baseline/candidat ou BLOCKED.
- Ventilation charge : 0,5 JP qualification + 1,5 JP fixtures/tests + 1 JP revue.
- Anti-doublon : Réutiliser CLD-03/04 et fixtures UTF-8; ajouter seulement pagination/politiques.
- Livrables : socle commun + matrice de tests avec ID, oracle, résultat, preuve, version, auteur et revue; décision GO/NO-GO/BLOCKED.

## EXT-EVD-HEARTBEAT — Continuous Evidence Heartbeat
- Difficulté : L3 ; charge brute 3 JP ; priorité P1 ; statut NOT_RUN.
- Sources : WATCH-108/103 dans registre PR #71. Parent : COMP-LAB-005 ; #64 EVD-01/03/04.
- Profil : OPERATE SOC/SRE + BUILD Evidence Engineer.
- Architecture : Fichier témoin VM Linux → Wazuh agent whodata → manager/indexer → collecteur fraîcheur → alerte.
- Justification : Wazuh collecte FIM; collecteur Python/Prometheus candidate mesure événements attendus, indépendamment du statut service.
- Prérequis : 4–8 vCPU, 16 Gio; VM jetable Linux, auditd, Wazuh 4.14.11 candidat, horloge UTC, stockage test.
- Procédure détaillée :
1. Qualifier #42060 et configuration whodata supportée, figer versions.
2. Générer toutes les 60 s un événement témoin identifié sur chemin fictif; collecter heure émission/réception.
3. Redémarrer agent en sandbox et observer sans présumer reproduction; injecter perte simulée séparément.
4. Définir alerte si absence > 3 périodes et délai cible 5 min; état UNKNOWN/ERROR, pas PASS.
5. Tester reprise, doublons, expiration, export et nettoyage.
- Critères de validation : 10 événements de référence, interruption simulée détectée ≤5 min, reprise tracée, 0 état PASS en absence de preuve; reproduction ou non-reproduction documentée.
- Ventilation charge : 0,5 JP préparation + 1,5 JP tests + 1 JP revue.
- Anti-doublon : Réutiliser EVD-03 et EVD-04; ne pas doubler collecte ni TSA.
- Livrables : socle commun + matrice de tests avec ID, oracle, résultat, preuve, version, auteur et revue; décision GO/NO-GO/BLOCKED.

## EXT-GRC-VERSION — Regulatory Document Version Integrity
- Difficulté : L2–L3 ; charge brute 2 JP ; priorité P1 ; statut NOT_RUN.
- Sources : WATCH-105/109/112/116 dans registre PR #71. Parent : COMP-LAB-006/001 ; #66 GRC-03/04, #63 OSC-02.
- Profil : BUILD GRC Engineer + relecteur conformité.
- Architecture : Git référentiel → CISO Assistant sandbox → workflow éditeur/relecteur → version active → audit.
- Justification : Git pour provenance; GRC pour workflow et responsabilités; OSCAL pour représentation structurée.
- Prérequis : 4 vCPU, 8 Gio; Compose, CISO Assistant version/édition qualifiée, PostgreSQL et sauvegarde; référentiels fictifs.
- Procédure détaillée :
1. Lire #5443 et qualifier capacités; créer trois révisions v1–v3 et deux rôles distincts.
2. Approuver/publier v1 puis v2; tenter publication ancienne et modification sans droit.
3. Tester dates d'effet, version future et retrait; comparer UI/API/export.
4. Restaurer via procédure supportée et vérifier historique; relever écarts sans contournement.
5. Export rapport et revue indépendante.
- Critères de validation : Version active unique par périmètre/date; historique complet, 0 remplacement silencieux; 12 scénarios partagés GRC-02/03; si produit ne supporte pas, écart explicite.
- Ventilation charge : 0,5 JP préparation + 1 JP tests + 0,5 JP revue.
- Anti-doublon : Réutiliser GRC-03/04 et OSC-02; pas de nouveau référentiel réglementaire.
- Livrables : socle commun + matrice de tests avec ID, oracle, résultat, preuve, version, auteur et revue; décision GO/NO-GO/BLOCKED.

## EXT-TPRM-PASSPORT — Vendor Compliance Passport
- Difficulté : L3–L4 ; charge brute 4 JP ; priorité P1 ; statut NOT_RUN.
- Sources : WATCH-095/096/111/112/114 dans registre PR #71. Parent : COMP-LAB-008/006 ; #66 GRC-02/04 ; #67 SUP-01/02/04 ; #64 EVD-02.
- Profil : BUILD GRC/DevSecOps + ADVISE risque tiers.
- Architecture : Trois fournisseurs fictifs → OSCAL catalogue → SBOM → preuves horodatées → CISO Assistant → vue limitée achats.
- Justification : OSCAL standardise; SBOM CycloneDX/SPDX à choisir; TSA locale RFC3161 assure horodatage; GRC suit exceptions.
- Prérequis : 8 vCPU, 16 Gio; Git, Trestle, CISO Assistant, outil SBOM et OpenSSL qualifiés; 3 fournisseurs fictifs, 20 contrôles.
- Procédure détaillée :
1. Définir critères critiques, dépendances, propriétaire, fréquence et juridiction; DORA comparatif seulement.
2. Mapper 20 contrôles OSCAL et trois fournisseurs; générer SBOM sur images de lab, preuves et hash.
3. Horodater via TSA existante, vérifier intégrité et expiration; contrôler visibilité par rôle.
4. Simuler preuve manquante, fournisseur indisponible et risque accepté avec échéance; tester sortie et restauration sur papier/sandbox.
5. Produire fiche limitée sourcée, sans certification ni score trompeur, revue achats/conformité.
- Critères de validation : 3 dossiers, 20 contrôles tracés, 100% preuves altérées/expirées détectées dans corpus, 0 divulgation hors rôle, exceptions approuvées et datées; couverture distincte de réussite.
- Ventilation charge : 1 JP cadrage + 1,5 JP intégration + 1 JP tests + 0,5 JP revue.
- Anti-doublon : Réutiliser EVD-02, SUP-02 et GRC-04; un seul passeport par fournisseur.
- Livrables : socle commun + matrice de tests avec ID, oracle, résultat, preuve, version, auteur et revue; décision GO/NO-GO/BLOCKED.

## Ordonnancement proposé
S1 : assurance et qualification Inji, cloud fixtures; S2 : interopérabilité, heartbeat et réconciliation après socles; S3 : agent KYB, GRC version et passeport après EVD-02/SUP-02. Charge à répartir à temps partiel, sans date imposée. Les WATCH-104/105/106/110 restent aussi du ressort des lots #62/#63/#67 ; ne pas créer de nouvelles extensions sans décision.

ConformAI : réutiliser seulement les enseignements sur couverture, preuves et workflows; aucun développement produit ni fournisseur d'identité présumé.
