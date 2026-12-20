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

