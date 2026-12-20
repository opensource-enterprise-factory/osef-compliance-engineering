# Extensions du portefeuille commercial — OSEF RegTech & Compliance Engineering — 20/12/2026

Statut CANDIDATE / NOT_SOLD / NOT_RUN. Sources : [WATCH COMP-20261220-01–10](../intelligence/2026/12/20-comp-01-10.md) ([PR #77](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/77)), [8 deltas Labs](../labs/extensions-2026-12-20.md) ([PR #78](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/78)), [6 Meetups](../meetups/extensions-2026-12-20.md) ([PR #79](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/79)), toutes fusionnées au 20/12/2026. Les neuf SKU/identifiants COMP-OFFER-001–009 et leurs issues #27–35, le [catalogue canonique](README.md) et [Finance #138](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/138) ont été relus. Aucun marqueur COMP-20261220 trouvé dans les neuf issues. Ce document propose des extensions de l'offre de référence, pas de nouveaux SKU ni d'ajouts de périmètre gratuits. Aucun contact, proposition envoyée, devis, commande, contrat, partenaire, licence de distribution, conformité ou SLA souscrit confirmé.

## Économie unitaire conservée (FCFA HT)
Les montants historiques sont des hypothèses internes, non des prix de marché, estimations validées ou chiffres d'affaires acquis. Coûts directs et ventilation des issues conservés ; marge brute = prix - coût direct, taux = marge/prix. Sensibilité illustrative : coût direct +20% à prix constant, sans implication de modification tarifaire. Les unités diffèrent : ne pas additionner prix par mission/mois/session comme un chiffre d'affaires prévisionnel.

| SKU / issue | Métier | Unité | Prix FCFA | Coût FCFA | Marge FCFA | Taux | Taux si coût +20% |
|---|---|---|---:|---:|---:|---:|---:|
| COMP-OFFER-001 / #27 | ADVISE | mission | 3 000 000 | 1 500 000 | 1 500 000 | 50% | 40% |
| COMP-OFFER-002 / #28 | ADVISE | mission | 2 500 000 | 1 200 000 | 1 300 000 | 52% | 42,4% |
| COMP-OFFER-003 / #29 | ADVISE | mission | 4 000 000 | 2 000 000 | 2 000 000 | 50% | 40% |
| COMP-OFFER-004 / #30 | BUILD | projet | 12 000 000 | 7 000 000 | 5 000 000 | 41,67% | 30% |
| COMP-OFFER-005 / #31 | BUILD | projet | 8 000 000 | 4 500 000 | 3 500 000 | 43,75% | 32,5% |
| COMP-OFFER-006 / #32 | BUILD | projet | 6 000 000 | 3 000 000 | 3 000 000 | 50% | 40% |
| COMP-OFFER-007 / #33 | BUILD | projet | 10 000 000 | 6 000 000 | 4 000 000 | 40% | 28% |
| COMP-OFFER-008 / #34 | OPERATE | mois | 2 000 000 | 1 100 000 | 900 000 | 45% | 34% |
| COMP-OFFER-009 / #35 | ADVISE | session | 3 000 000 | 1 200 000 | 1 800 000 | 60% | 52% |

La sensibilité alerte surtout #33 (28%) et #30 (30%) : revue des coûts réels avant devis, sans seuil imposé ni changement de prix. Les 17 JP bruts de la PR #78 sont une estimation de cadrage technique mutualisée, pas une charge client ni un coût commercial additionnel. Delta net à qualifier ; les temps de revue, licences/tiers, coûts d'environnement, disponibilité et déplacements doivent être chiffrés dans une WBS. Ne pas transposer automatiquement le coût chargé Finance #138 à Compliance. Exclusions inchangées : frais généraux, impôts, acquisition, déplacements exceptionnels, licences payantes et production hors contrat. Marge brute ≠ bénéfice net.
Conditions proposées existantes : #27–33 40/40/20% (commande/livraison intermédiaire/recette) ; #34 facturation mensuelle, onboarding séparé ; #35 50% commande/50% session. Calendrier contractuel, dépendances documentées, escalade et mesure via tickets et registre de livraison ; accusé de réception ≠ résolution. Tout dépassement du périmètre ou engagement additionnel : devis/avenant après validation.

## Marché à qualifier et mutualisation
- Cibles par fonction, non prospects vérifiés : DSI/RSSI, directions conformité, risques, audit, Data Office, plateformes cloud, banques/PSP/fintechs, assurances et grandes entreprises UEMOA ; CEMAC uniquement après vérification juridiction/fiscalité/devis. Les signaux CSSF/AMLA/UE/W3C/AfricaNenda sont comparatifs et non obligations UEMOA/CEMAC. Aucun marché public ni besoin client réel confirmé.
- Finance [#138](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/138) conserve DT-A01/A02/A03, DT-B01/B02, DT-O01/O02 et leurs prix/conditions : identité et échange sécurisé, notamment WATCH-03/04 et #115. #110/#135/#117 restent les socles KYC/AML. Pour WATCH-08/09/10, workflow AML/graphes/temporalité/inclusion à qualifier, pas de SKU AML Analytics inventé ni tarif transféré. Les activités génériques Compliance (mapping, preuves, GRC) sont facturables seulement si distinctes des lots Finance. WBS unique, retrait des JP/coûts partagés et attribution unique de chaque revenu ; responsable commercial unique. Aucun produit ConformAI vendu implicitement.
- Parcours commun : WATCH sourcée → Lab validé → Meetup validé → découverte consentie → qualification sponsor/besoin/périmètre/budget/décisionnaire/achat → devis et recette → ADVISE/BUILD/OPERATE. KPI proposés déjà dans les issues : 5 contacts qualifiés, 2 propositions et 1 commande cible par trimestre/offre ; objectifs non prévisions, aucune addition sans déduplication CRM. Mesurer cycle de vente, conversion, marge réelle, CAC et satisfaction. Partenaires par fonction à qualifier (aucune sollicitation).
- Gate : revalider sources et statut juridique, licences/versions, recette indépendante sur sandbox, sécurité/DPO/juriste, capacité, coûts, prix, contrat et exclusions. Aucun accès production ou données sensibles dans GitHub public. Livrer preuves/résultats réellement obtenus ; NOT_RUN n'est pas une preuve de capacité. Contributions upstream proposées seulement après reproduction et autorisation, sans données client.

## Rattachement WATCH–LAB–MEETUP–OFFRE
| WATCH | Lab et lot | Meetup | Offre générique principale et appuis |
|---|---|---|---|
| 01 | #18/#64 | #24 | #33 / #27,#34 |
| 02 | #16/#62 | #23 | #31 / #32,#34 |
| 03/04 | Finance #135 L2/L4/L5/L7 | Finance #115 | Finance #138 / #28,#31,#33 si périmètres distincts |
| 05 | #21/#69 | #26 | #28 / #30,#34 |
| 06 | #20/#68 | #25 | #29 / #35 |
| 07 | #19/#66 | #26 | #30 / #27,#34 |
| 08/09 | Finance #110/#135 | Finance #117 | #28 pour mapping générique / #30,#34 uniquement distincts ; spécialisation AML à qualifier |
| 10 | Finance #135 L7 | Finance #117 | #27/#35 génériques / Finance selon périmètre |

## COMP-OFFER-001 — [Compliance Assessment #27](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/27) | ADVISE
**Extension proposée :** diagnostic des lacunes de couverture CTI, qualité des preuves, risques tiers et gouvernance de friction/recours ; WATCH-01/07/10, Labs #18/#19/#21 et Finance #110/#135 (lecture des interfaces uniquement), Meetups #24/#26/#117. Clients à qualifier : DSI/RSSI, audit/risques bancaires et PSP ; sponsor et contrôle difficile à prouver, sources de preuve, criticité, collecte manuelle, contrat tiers, indicateurs d'expérience.
**Périmètre conservé :** 10 jours ouvrés, un SI, ≤15 entretiens, ≤30 contrôles échantillonnés. Livrer diagnostic et risques, analyse de couverture et fraîcheur, 90 jours d'actions priorisées, différencier absent/inconnu/non applicable, identifier dépendances et limites. Recette : 30 contrôles maximum avec état/source/responsable et restitution ; pas de certification ou test intrusif.
**Économie :** 3 000 000 prix ; 1 500 000 coût (900k ingénierie, 350k revue/pilotage, 250k logistique/outils) ; 1 500 000 marge, 50%. SLA : accusé 1 j ouvré, rapport 10 j après éléments, correction factuelle 5 j.
**Compétences/partenaires :** ADVISE audit/GRC + Evidence Engineer, auditeur indépendant, expert risque tiers. Transition : #28 si mapping distinct, #33 ou #30 si pilote, #34 après recette ; pas de diagnostic DT-A02 dupliqué. Contribution : checklists de preuves/écarts anonymisées et reproduction Wazuh si pertinente.

## COMP-OFFER-002 — [Regulatory Mapping #28](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/28) | ADVISE
**Extension proposée :** calendrier des obligations/dates d'effet, mapping reporting et conditions d'acceptation des attestations, tiers et contrôle de risques pays. WATCH-03/04/05/07/09 ; #14/#20/#63/#69 et Finance #135 ; Meetups #22/#25/#26/#115/#117. Cibles : conformité/juridique/risques des banques/EP ; qualifier corpus officiellement accessible, juridiction, changements de listes, taxonomie et exigences de preuve.
**Périmètre conservé :** 10 jours ouvrés, un corpus autorisé, une juridiction, ≤40 obligations ; comparatifs étrangers signalés, autre juridiction/validation juridique hors scope sur devis. Livrer matrice source/article/version/date effet/statut/juridiction/contrôle/preuve/responsable, ambiguïtés et OSCAL candidat. Recette : chaque exigence mappée ou explicitement bloquée, validation humaine, pas de changement de liste avant date effective ; ni soumission CSSF ni transposition BCEAO. Le retrait de Côte d'Ivoire annoncé par UE doit être revalidé avant usage.
**Économie :** 2 500 000 prix ; 1 200 000 coût (700k analyse, 350k revue juridique provisionnée, 150k outils/pilotage) ; 1 300 000 marge, 52%. SLA : accusé 1 j, matrice 10 j après corpus complet, correction 5 j ouvrés.
**Compétences/partenaires :** ADVISE juriste habilité/Standards Engineer et expert reporting ; communauté OSCAL Compass sans affiliation. Transition : #31 contrôles automatisables, #30 GRC ; DT-A02 Finance pour confiance fédérée autonome ; une seule matrice facturée. Upstream : exemples de mapping synthétique après validation.

