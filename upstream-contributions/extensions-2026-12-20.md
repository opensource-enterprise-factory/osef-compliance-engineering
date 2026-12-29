# Backlog des contributions upstream — OSEF RegTech & Compliance Engineering — 20/12/2026

Sources OSEF : [10 WATCH](../intelligence/2026/12/20-comp-01-10.md) ([PR #77](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/77)), [8 deltas Labs](../labs/extensions-2026-12-20.md) ([PR #78](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/78)), [6 Meetups](../meetups/extensions-2026-12-20.md) ([PR #79](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/79)), [9 offres](../commercial-offerings/extensions-2026-12-20.md) ([PR #80](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/80)), toutes fusionnées au 20/12. Référentiel : [contributions existantes](README.md), #36–42 relues ; aucun marqueur COMP-20261220 dans ces issues. Neuf pistes actives à qualifier, deux parcours historiques préservés sans nouveau signal. Aucun nouveau Lab, issue OSEF ou SKU ; aucun ticket, commentaire, PR, candidature ou contact upstream effectué. Aucun mandat mainteneur, sujet réservé, état de test, contribution acceptée ou fusion garantie.

## Statuts et gates
- OPEN désigne seulement l'état du ticket public relu le 20/12/2026 ; ne vaut ni disponibilité ni attribution. Les pistes 1–6 ont un ticket amont vérifié ; les pistes 7–9 sont des sujets OSEF de préparation documentaire, aucun besoin/ticket amont confirmé. OpenSCAP #40 et Prowler #41 demeurent en veille, non comptés comme nouvelles pistes. CSSF, AMLA, UE et AfricaNenda sont sources institutionnelles, pas dépôts logiciels ; aucune candidature AMLA ni envoi de commentaire réglementaire autorisé.
- Avant travail : relire ticket, discussion, assignees, PR ouvertes/fermées, doublons sémantiques, versions et licence au commit, CONTRIBUTING, SECURITY/CODE_OF_CONDUCT, DCO/CLA, règles IA et attribution. Identifier propriétaire, pair reviewer et canal autorisé ; un ticket assigné = coordonner après accord, jamais s'auto-attribuer. Un correctif en cours = tester/relire si utile, pas de PR concurrente. En cas d'information sensible, traiter en privé via politique de sécurité, aucune publication GitHub publique.
- Environnement local jetable/isolé, mocks et fixtures fictives, aucune donnée personnelle, clé ou service de production, aucune redistribution non autorisée, pas de reproduction offensive. PR-only interne ; livrer environnement/tag/SHA/digest/licence, oracle, reproduction minimale, résultats réels et limites, tests et logs expurgés, avis indépendant et proposition de message anglais. Les résultats attendus sont distincts des résultats obtenus. Pas de sollicitation upstream avant validation expresse.
- États : CANDIDATE → QUALIFIED → REPRODUCED / NOT_REPRODUCED / BLOCKED → INTERNAL_REVIEW → AUTHORIZED_TO_SUBMIT → SUBMITTED → CHANGES_REQUESTED/ACCEPTED/MERGED/CLOSED. À présent, tous CANDIDATE / NOT_RUN, aucun passage de gate acquis. Archiver le lien et statut amont réels, jamais de PR de faible valeur ou artificielle.
- Effort brut de préqualification proposé : 15 JP (1 JP=8 h), non validé ; réemploi strict des 17 JP bruts PR #78, des parcours #36–42 et Finance #135. Delta net non estimé ; ne pas additionner automatiquement, pas de charge client ni de budget/vendeur engagé.

## Priorités et rattachement des pistes
| Piste | Projet | Situation vérifiée ou à qualifier | Socle | JP bruts |
|---|---|---|---|---:|
| 01 | Wazuh | #42816 OPEN non assigné | #18/#64 | 2 |
| 02 | Kyverno | #19354/#19355 OPEN, doublons apparents ; RC | #39/#16/#62 | 2 |
| 03 | W3C Recognized Entities | #120/#176 OPEN assignés, revue coordonnée ; 17/01/2027 | Finance #135 | 3 |
| 04 | W3C Forgery Defense | #7 OPEN non assigné ; PR #9/#11 déjà ouvertes | Finance #135 | 1 |
| 05 | Arelle | #2349 OPEN non assigné ; #2441 assigné | #21/#69 | 2 |
| 06 | CISO Assistant | #5443 OPEN non assigné ; reproduire uniquement en sandbox | #42/#19/#66 | 2 |
| 07 | OSCAL | exemple de preuve synthétique à qualifier, aucun ticket | #36/#14/#63 | 1 |
| 08 | Compliance Trestle | test de validation et documentation candidats, aucun ticket | #37/#14/#63 | 1 |
| 09 | OPA | règles temporelles et tests candidats, aucun ticket | #38/#15/#62 | 1 |

## UP-COMP-20261220-01 — Wazuh : couverture CTI
- Priorité P1 ; L3 ; Evidence Engineer + SOC/SRE ; 2 JP bruts. [Wazuh #42816](https://github.com/wazuh/wazuh/issues/42816) ouvert/non assigné au 20/12, [tracker Debian](https://security-tracker.debian.org/tracker/CVE-2026-10536), [Wazuh CTI](https://cti.wazuh.com/vulnerabilities/cves/CVE-2026-10536). Signal communautaire du 19/12 sur Debian 12 et Wazuh 4.14.5, pas défaut confirmé. Vérifier distinction paquet source, binaire curl et bibliothèque libcurl ; ne pas assimiler présence en inventaire et exposition.
- Réemploi : WATCH-01, #18/#64 EVD-03/04, #67, Meetup #24, offre #33. Relecture de l'issue et de possibles corrections avant tout développement.
- Travail interne : reproduire comparaison d'inventaire/CTI/tracker avec fixtures synthétiques et métadonnées publiques datées ; distinguer gravité, exposition, absence de données, résolution différée, mapping des packages et télémétrie. Consigner version, écart et statut CTI ; aucun exploit de CVE ni installation exposée.
- Livrable : tableau attendu/réel, résultat reproductible (ou non), extrait expurgé et questions de couverture/précision utiles au ticket existant. Si résultat nouveau et non sensible, proposer réponse au fil existant seulement après autorisation ; pas de nouvel avis de vulnérabilité ni déclaration de fix. Gate : revue sécurité et vérification des composants/licences GPL applicables au commit.

## UP-COMP-20261220-02 — Kyverno : fiabilité de la recette et releases candidates
- Priorité P1 ; L3/L4 ; Policy Engineer + Go/QA ; 2 JP bruts. [#19354](https://github.com/kyverno/kyverno/issues/19354) et [#19355](https://github.com/kyverno/kyverno/issues/19355), ouverts/non assignés, contiennent le même signal CLI. Ne pas les compter comme deux bugs ; identifier le canonique avant toute soumission. [Release rc](https://github.com/kyverno/kyverno/releases/tag/v1.19.3-rc.1) décrit des échecs de tests ; aucun lien causal avec les deux issues n'est établi.
- Réemploi : WATCH-02, COMP-UPSTREAM-004 #39, LAB-003 #16, POL-01/04 #62, Meetup #23, offres #31/#32. Moteur/CLI : [kyverno/kyverno](https://github.com/kyverno/kyverno), bibliothèque : [kyverno/policies](https://github.com/kyverno/policies) seulement si besoin d'exemple. Apache-2.0 du repo à revalider par commit.
- Travail : baseline stable et RC en kind isolé, comparer couverture attendue/réelle et résultat de tests CLI, ajouter cas de contrôle non évalué, code de sortie et rapport explicites ; aucun déploiement prod. Examiner travaux de mainteneurs existants et méthode de test CLI, ne pas transformer un échec non expliqué en vulnérabilité publiée.
- Livrable : test de régression minimal et artefacts versionnés indépendants, possibilité de doc/test suivant les mainteneurs. Aucun patch amont avant revue et canonisation #19354/#19355 ; traiter souci de sécurité par politique privée.

## UP-COMP-20261220-03 — W3C Recognized Entities : tests interopérables et confiance
- P1 échéance ; L4 ; Identity/Standards Engineer + juriste/DPO ; 3 JP bruts. [Annonce du 17/12](https://www.w3.org/news/2026/w3c-invites-implementations-of-recognized-entities-v1-0/), [CR Snapshot](https://www.w3.org/TR/vc-recognized-entities-1.0/) expérimental non destiné à la production. Commentaires attendus le 17/01/2027. [#120 test suite](https://github.com/w3c/vc-recognized-entities/issues/120) OPEN assigné ; [#176 continuum de confiance](https://github.com/w3c/vc-recognized-entities/issues/176) OPEN assigné. Aucun mandat.
- Réemploi : WATCH-03, Finance [#135](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135) L2/L4/L5/L7/EXT-KYC-ASSURANCE/INTEROP, #63 OSC-02, Meetup Finance #115, Finance #138. Qualification de deux vérificateurs sur même socle ; un mock n'est pas une implémentation.
- Travail interne : lire cas de #120 et #176, émetteurs fictifs connus/inconnus, validation attendue, date/statut, domaines distincts, oracle et limites. Proposer matrice de conformité au test suite et cas de test synthétiques si contribution complémentaire ; ne pas concurrencer titulaire. Distinguer reconnaissance/validité de preuve/décision KYC, aucune preuve d'identité réelle.
- Livrable : matrice des 12 variantes déjà prévues, observations d'interopérabilité, question structurée (si non déjà traitée) pour existing issue. Cible interne proposée 08/01/2027 pour revue, 12/01 décision d'autoriser ou non tout retour avant 17/01. Aucun envoi si revue/mainteneur/autorisation manquants.

## UP-COMP-20261220-04 — W3C VC Forgery Defense : cohérence de la documentation et des menaces
- P1 ; L4 ; Security/Standards Engineer ; 1 JP brut. [Working Draft du 17/12](https://www.w3.org/TR/2026/WD-vc-forgery-defense-1.0-20261217/), [issue #7](https://github.com/w3c/vc-forgery-defense/issues/7) OPEN/non assignée (liens aux modèles de menace VCDM/Data Integrity). [PR #9](https://github.com/w3c/vc-forgery-defense/pull/9) et [PR #11](https://github.com/w3c/vc-forgery-defense/pull/11) ouvertes ; ne pas reproduire leurs correctifs. Aucun calendrier de consultation supposé identique au CR-RE.
- Réemploi : WATCH-04, Finance #135, #67, Meetup #115, Finance #138. Ne pas implémenter cryptographie maison ; revue spécifications avant tout test.
- Travail : comparer les renvois publics au modèle de menace, expliciter contrôles et limites en cas de clés révoquées ou témoins indisponibles, identifier si #7 reste pertinent sur dernière version. Produire tableau source/section/recommandation de clarification, fixtures artificielles valides/invalides uniquement si test suite ou oracle supporté. Toute faiblesse de sécurité nouvelle transmise par voie privée appropriée après décision.
- Livrable : note en anglais avec liens et diff documentaire éventuel, revue cryptographique indépendante ; commentaire éventuel dans la discussion existante seulement si non redondant et autorisé. Aucune garantie post-quantique ni modification de PR d'autrui.

## UP-COMP-20261220-05 — Arelle : documentation de l'API de validation XBRL
- P1 ; L2/L3 ; Python/Data Engineer + reporting ; 2 JP bruts. [Arelle #2349](https://github.com/Arelle/Arelle/issues/2349) OPEN/non assigné : amélioration doc Session API, paramètres et cycle de vie des logs. [#2441](https://github.com/Arelle/Arelle/issues/2441) OPEN assigné : gestion d'un package de taxonomie invalide, piste de lecture seulement. [Projet et CONTRIBUTING](https://github.com/Arelle/Arelle). Ne pas utiliser une taxonomie restreinte sans autorisation.
- Réemploi : WATCH-05 (CSSF/EBA XBRL), LAB-008 #21, REP-02/03 #69, Meetup #26, #28/#30. Pas d'assertion de compatibilité EBA/CSSF ni de format officiel testé.
- Travail : qualifier version, licence et guide ; reprendre cas de trois entités fictives, exécuter deux validations successives et erreur sur schéma synthétique dans session locale ; vérifier cycle et provenance des logs, distinguer erreurs et avertissements. Examiner les docs actuelles précisément sur #2349 et PR liées. Si manque confirmé, préparer petit exemple/relecture de doc, pas un changement API.
- Livrable : notebook ou script reproductible, sorties expurgées, exemple doc minimal en anglais, verdict doc actuelle suffisante ou lacune. Demander accord amont avant soumission ; #2441 non repris sans coordination.

## UP-COMP-20261220-06 — CISO Assistant : intégrité des versions et audit des tiers
- P1 ; L3 ; GRC Engineer + QA ; 2 JP bruts. [#5443](https://github.com/intuitem/ciso-assistant-community/issues/5443) OPEN/non assigné au 20/12 : révision ancienne présentée comme en attente et comportement de publication rapporté. [Guide officiel](https://github.com/intuitem/ciso-assistant-community/blob/main/CONTRIBUTING.md). Signal historique de la veille 03/12, non nouveauté 20/12 ; le rapprochement EXT-GRC-VERSION avec WATCH-07/09 est fonctionnel.
- Réemploi #42, #19, #66 GRC-03/04/EXT-GRC-VERSION/EXT-TPRM-PASSPORT, Meetup #26, offres #30/#34. Pas de nouvelle plateforme. Vérifier licence/édition Community, conventions UX, version et règles de divulgation privée.
- Travail : label et historique de trois révisions de documents fictifs dans sandbox personnelle, cas version active/ancienne, inventaire et statut GRC, oracle de provenance, restauration et traces sans données client. Vérifier corrections/PR existantes et statut avant tentative. Tester absence de succès silencieux ; aucune action sur référentiel réel, aucun contournement de contrôle.
- Livrable : table d'états, écart ou non-reproduction, preuve minimale expurgée, test ou clarification d'UX si mainteneurs intéressés. Si potentiel de sécurité nouveau, appliquer SECURITY privé, ne pas publier de détails ni de procédure d'exploitation.

## UP-COMP-20261220-07 — OSCAL : exemples de preuve et provenance
- P2 ; L2 ; Standards Engineer ; 1 JP brut. [NIST OSCAL](https://github.com/usnistgov/OSCAL), [exemples oscal-content](https://github.com/usnistgov/oscal-content/blob/main/examples/catalog/basic-catalog.md). Aucun ticket amont individuel confirmé ; piste de préparation uniquement. Ne pas dupliquer exemples et modèles existants.
- Réemploi #36, LAB-001 #14, #63, WATCH-01/03/05/07/09, Meetup #22/#26, #28/#33. Séparer modèle de contrôle, résultat de test et provenance, date d'effet d'un document vs observation.
- Travail : 10 contrôles fictifs sans texte réglementaire protégé, un état inconnu et une erreur de référence, valider avec schéma épinglé JSON/XML ; comparer aux exemples officiels et déterminer une lacune réelle d'explication. Livrable : exemple bilingue interne, test positif/négatif et note de différence avec les exemples existants ; upstream en anglais seulement après accord, pas de traduction intégrale non autorisée.

## UP-COMP-20261220-08 — Compliance Trestle : CI de validation
- P2 ; L3 ; Python/pytest/Git CI Engineer ; 1 JP brut. [Repo](https://github.com/oscal-compass/compliance-trestle), [guide officiel](https://oscal-compass.github.io/compliance-trestle/latest/contributing/mkdocs_contributing/). Apache-2.0 annoncée, à confirmer au commit ; vérifier DCO. Aucun ticket identifié, préparation et déduplication obligatoires.
- Réemploi #37/#14/#21/#63, fixture OSCAL de piste 07, WATCH-05/07/09, Meetup #22/#26, #28/#31. Travail : utiliser un corpus synthétique versionné, validation schéma et erreur de référence, trace CI et messages d'erreur ; cas négatif déterministe et suite ciblée des tests. Comparer doc officielle et tests existants ; si lacune confirmée, préparer test/doc minimal suivant conventions.
- Livrable : scripts, CI locale, résultat avant/après si correction, test/documentation et décision interne ; pas de nouveau test si déjà couvert. Ne pas dupliquer la fixture dans deux Labs ; faire référence au même artefact avec licences compatibles.

## UP-COMP-20261220-09 — OPA : preuves de décision et dates d'effet
- P2 ; L2/L3 ; Policy Engineer Rego/QA ; 1 JP brut. [Contribution OPA](https://www.openpolicyagent.org/docs/contributing), [Policy testing](https://www.openpolicyagent.org/docs/policy-testing), [guide code](https://www.openpolicyagent.org/docs/contrib-code). Aucun ticket amont confirmé ; sujet pédagogique OSEF, pas bug moteur.
- Réemploi #38, LAB-002 #15/#62, WATCH-03/09, Finance #110/#135, Meetups #22/#117, #28/#31. Distinguer décision de politique générique et règle réglementaire. Cas de liste fictive future, source inconnue, décision expirée ; fixtures originales et oracle indépendant ; tests allow/deny/unknown explicites, sans prétendre qu'OPA implémente un état métier natif UNKNOWN.
- Livrable : tests Rego et résultat, documentation de limites et différence démontrée vs exemples officiels, test moteur Go seulement si vrai défaut confirmé. Si contribution à OPA, tests requis et commits signés selon guide ; ne publier aucune règle ou liste réelle.

## Parcours historiques conservés, non nouveaux
- #40 OpenSCAP ([dépôt](https://github.com/OpenSCAP/openscap)) : réemploi #18, distinguer couverture SCAP de CTI Wazuh. Aucun défaut propre OpenSCAP identifié dans WATCH-01 ; proposer travail upstream seulement sur anomalie SCAP reproduite.
- #41 Prowler ([guide](https://github.com/prowler-cloud/prowler/contribute)) : réemploi #17/#65 ; WATCH-02 concerne Kyverno et non un nouveau défaut Prowler. Ne pas créer une fiche Prowler ni requalifier les issues historiques sans signal indépendant.
- NetworkX, PostgreSQL/pgvector, Inji, X-Road et autres composants des labs : réemploi prévu, pas de nouveau besoin upstream démontré. Veiller à ce que les propositions servent réellement les projets.

## Mobilisation proposée des 20 ingénieurs (sans affectations nominatives)
| Équipe de 4 proposée | Pistes | Priorité et résultat attendu |
|---|---|---|
| A Evidence & Policy | 01,02 | Reproductions CTI et gate CLI, aucun correctif présumé |
| B Digital Trust | 03,04 | Dossier revue W3C et décision avant échéance CR |
| C Standards & Reporting | 05,07,08 | Fixture commune, validation, documentation XBRL/OSCAL/Trestle |
| D GRC & Policy | 06,09 | Tests d'intégrité de version et politique temporelle |
| E QA/Governance | transverse | Licences, sécurité, relecture indépendante, déduplication, état des preuves et autorisation |
La capacité soirs/week-ends, disponibilités et allocation nette restent à confirmer avec les responsables des projets. Jalons indicatifs : 21–27/12 sélection/lecture ; 28/12–03/01 reproduction et documentation ; 04–08/01 revue ; 09–12/01 décision ; éventuel envoi W3C autorisé avant 17/01. Aucun résultat prévu n'est acquis. Mesurer pistes qualifiées, reproductibles, soumises, retour mainteneurs et fusion réelle séparément. Une non-reproduction honnête ou un doublon documenté est un résultat utile. Les autres échéances upstream sont à vérifier.

## Suite
Après approbation, rattacher les parcours existants #36–42 et Finance #135 aux sections pertinentes par lots de deux, sans doublon. Pour Wazuh/W3C/Arelle, décider si de nouvelles issues de suivi OSEF sont justifiées après qualification ; aucune création à ce stade. Aucune contribution externe automatique.

