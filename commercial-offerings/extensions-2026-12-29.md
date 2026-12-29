# OSEF — Extensions commerciales RegTech & Compliance Engineering — 29/12/2026

Statut CANDIDATE / NOT_SOLD / NOT_RUN. Références : [8 WATCH](../intelligence/2026/12/29-comp-01-08.md) PR #88 fusionnée, [Meetups](../meetups/extensions-2026-12-29.md) [PR #89 fusionnée](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/89), [catalogue canonique](README.md), [extension 20/12](extensions-2026-12-20.md). Neuf issues existantes #27–35 relues. [PR #86 du 27/12](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/86) est ouverte : complément indépendant, pas de duplication des spécialisations, ne pas supposer qu'elle est fusionnée. [BP #82](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/82) ouvert, non modifié. [Finance #135/#136 et PR #172 fusionnée](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/pull/172) déjà documentés, [offre Finance #138](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/138) reste propriétaire de la spécialisation KYC fédéré/échange, [registre #137](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/137) intact.
Déduplication : chemin cible absent sur main, recherche PR et branche du 29/12 sans extension commerciale, catalogue et historique #80/#86 relus ; revue sémantique inter-dépôts non exhaustive. 9 extensions des SKU historiques, aucun nouveau SKU, prix, contrat, marge, SLA, périmètre ni client modifié. Les sources externes sont héritées des WATCH et de Finance #172, non revérifiées en externe ici ; qualifier version/licence/texte et applicabilité avant devis. Réemploi des Labs historiques #14–21 et lots #62–69 ; aucun nouveau Lab, Meetup ou exécution.

## 1. Parcours commerciaux issus des Meetups (angles, non offres autonomes)

| Priorité proposée | Parcours et résultat acheté | Entrée ADVISE | BUILD si besoin séparé | OPERATE après recette | Gate et décision |
|---|---|---|---|---|---|
| P1 | #26 UMOA Cyber Compliance Readiness / résilience : inventaire, responsabilités, plan d'écarts et preuves | #27 ou #28 selon besoin | #31/#33 ou #30 si GRC distincte | #34 | assujettissement et textes locaux vérifiés, preuve de reprise et écarts |
| P1 | #22 Standards to Evidence : matrice source-cible, OSCAL et politiques | #28, #27 si diagnostic distinct | #31, #33 si collecte distincte | #34 | relation documentée sans équivalence ni PASS réglementaire présumé |
| P1 | #23 Cloud/SaaS Compliance : visibilité posture et contrôle manuel | #27 | #32, #31 seulement si pipeline/policies distincts | #34 | couverture, permissions lecture seule et recette |
| P1 | #25 Agentic AI Compliance Engineering : inventaire usages, autorisations, revue humaine et rapports | #29, #28 si mapping distinct | #31/#33, #30 si plateforme distincte | #34 | aucun envoi externe ni action privilégiée non autorisée ; besoin de pilote d'agent hors SKU |
| P1 | Finance #136 KYC Vendor Security Assurance : tiers, habilitations, traçabilité et portabilité | Finance #138 DT-A02 ; #27/#28 uniquement diagnostic/mapping générique distinct | DT-B02 ; #30/#31/#33 uniquement lots génériques distincts | DT-O02, #34 si périmètre différent | droits des données, preuves, recours humain, décision de l'établissement |
| P2 | #35 Academy : session d'entreprise sur un seul thème choisi des cinq | #35 | non inclus | non inclus | exercice vérifié et bilan pédagogique |

Pas de forfait global des offres d'une ligne. Sélectionner le parcours et la juridiction avec sponsor, construire une WBS unique, préciser dépendances et crédits des travaux déjà livrés. Les relations #26/#22 et #23/#24 ne justifient pas deux factures pour la même preuve. Les Meetups sont des occasions de découverte, non des commandes. Aucun contact effectué. Les dossiers WATCH MFSA et PCI DSS/DORA sont comparatifs, pas de transposition automatique UMOA/CEMAC ; NIST RMF est un projet volontaire selon WATCH ; Regnology un benchmark commercial, pas un composant open source confirmé. OpenSanctions données et code Yente sont des droits distincts ; pas de licence de données ou mesure biométrique réelle incluse.

## 2. Économie unitaire préservée
Sources : issues #27–35 et catalogue initial. FCFA XOF HT, M = million. Prix/coûts/marges directs historiques **indicatifs**, non devis/prix de marché. Marge = prix − coût ; taux = marge/prix, hors frais généraux/acquisition/fiscalité. Coûts +20% à prix constant = stress illustratif, aucune modification du budget ou du BP. Les unités (mission/projet/mois/session) ne s'additionnent pas en chiffre d'affaires.

| SKU / issue | Métier / unité | Prix M | Coût M | Marge M | Marge % | Stress marge % |
|---|---|---:|---:|---:|---:|---:|
| COMP-OFFER-001 / #27 | ADVISE mission | 3 | 1,5 | 1,5 | 50 | 40 |
| COMP-OFFER-002 / #28 | ADVISE mission | 2,5 | 1,2 | 1,3 | 52 | 42,4 |
| COMP-OFFER-003 / #29 | ADVISE mission | 4 | 2 | 2 | 50 | 40 |
| COMP-OFFER-004 / #30 | BUILD projet | 12 | 7 | 5 | 41,67 | 30 |
| COMP-OFFER-005 / #31 | BUILD projet | 8 | 4,5 | 3,5 | 43,75 | 32,5 |
| COMP-OFFER-006 / #32 | BUILD projet | 6 | 3 | 3 | 50 | 40 |
| COMP-OFFER-007 / #33 | BUILD projet | 10 | 6 | 4 | 40 | 28 |
| COMP-OFFER-008 / #34 | OPERATE mois | 2 | 1,1 | 0,9 | 45 | 34 |
| COMP-OFFER-009 / #35 | ADVISE session | 3 | 1,2 | 1,8 | 60 | 52 |

La ventilation des coûts directs de chaque issue reste canonique. Les tarifs candidats Finance #138 DT-A02 6M/3,6M/40%, DT-B02 20M/13M/35%, DT-O02 1,5M/0,9M/40% par mois sont repris pour référence seulement ; ne jamais additionner automatiquement à un SKU Compliance. Arbitrer particulièrement #33 (stress 28%) et DT-B02 (stress historique 22%) avant offre ; seuil indicatif Finance 30% à confirmer pour portefeuille Compliance. Coûts réels, déplacements, licences, achats tiers, charges et capacité doivent être estimés ; ne pas convertir les durées calendaires en JP facturables. 2 JP nets documentaires Meetups #89 et 9 JP nets candidats Finance #172 ne sont ni budget contractuel ni capacité déjà consommée ; ne pas les recompter. Budget événementiel/CAC distinct ; aucune modification BP, scénario de revenu ni marge souscrite.

## 3. Extensions ciblées des neuf SKU existants

### COMP-OFFER-001 — [Compliance Assessment #27](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/27) — ADVISE
- Angle complémentaire : #26 résilience, et #23 posture ou Finance #136 assurance du tiers (choisir un seul échantillon). WATCH 01/02/03/04/07 ; Labs #18/#21/#19/#17, Finance #135 en référence. DG/DSI/RSSI/audit/conformité/risques tiers. Qualification : services critiques, interruptions, RTO/RPO actuels déclarés vs prouvés, propriétaires des preuves, accès, contrats de tiers, dépendances, sponsor, budget et achat.
- **Périmètre conservé :** 10 jours ouvrés, un SI, ≤15 entretiens, ≤30 contrôles échantillonnés. Diagnostic, matrice preuves/contrôle/risque/responsable, écarts de couverture et plan 90 jours ; comparer les référentiels seulement à titre documentaire. Recette : 100% des contrôles de l'échantillon avec état et source ou écart explicite, restitution et validation écrite. Aucun pentest, audit PCI, certification, biométrie, homologation ni garantie de disponibilité.
- Économie et SLA historiques #27 : 3M/1,5M/50%, accusé 1 j ouvré, rapport 10 j après prérequis, correction factuelle 5 j ouvrés. Compétences architecte SI/GRC, RSSI, BA, juriste/DPO selon sujet ; auditeur indépendant ou cabinet local potentiel (pas partenariat). Prochain lot #28 ou BUILD séparé, créditer diagnostic déjà réalisé.

### COMP-OFFER-002 — [Regulatory Mapping #28](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/28) — ADVISE
- Angle #22/#26 : rapprochement PCI DSS v4.0.1–DORA (source/objectif/périmètre) et exigences locales qualifiées ; WATCH 03/06/01, Finance #136/SEBI 07 uniquement référence comparative. Labs #14/#63/#20. Directions conformité/juridique/monétique/audit, qualifier corpus licite, juridiction, assujettissement, propriétaire, version et interprétation, volume d'obligations et écarts.
- **Périmètre conservé :** 10 jours ouvrés, un corpus, une juridiction, ≤40 obligations. Matrice obligation/contrôle/preuve/responsable/échéance/relation, OSCAL candidat, registre d'incertitudes, atelier juridique. Critère : obligations convenues sourcées, mappées ou BLOCKED, revue indépendante des relations non équivalentes ; pas de conformité déduite du mapping, texte intégral/document de correspondance à qualifier et droits de reproduction à vérifier. Pas de deuxième cartographie SEBI/UE incluse ; juridiction supplémentaire sur devis.
- Économie/SLA #28 : 2,5M/1,2M/52%, accusé 1 j ouvré, matrice 10 j après corpus complet, corrections 5 j ouvrés. Standards Engineer, analyste conformité et juriste habilité potentiel ; communauté OSCAL Compass à qualifier, aucun accord. #31 si automatisation distincte.
