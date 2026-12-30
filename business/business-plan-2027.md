# OSEF — RegTech & Compliance Engineering — Business Plan 2027

**COMP-BP-2027 | v0.1 | 20/12/2026 | PROPOSÉ — NON VALIDÉ — NOT_SOLD.** Tous les montants et volumes 2027 sont des scénarios internes conditionnels, pas des commandes, des budgets autorisés, des chiffres de marché ou des prévisions garanties. FCFA HT, hors financement, fiscalité, TVA, amortissements et rémunérations non incluses dans les coûts proposés. Aucune prospection ni affectation réelle.

## 1. Thèse et périmètre

Transformer la veille RegTech en services d'ingénierie reproductibles : **WATCH → LAB → MEETUP → ADVISE → BUILD → OPERATE → upstream**. L'entreprise cliente conserve la responsabilité de sa conformité : OSEF produit des contrôles, des preuves techniques, des intégrations, des matrices et des services d'exploitation ; ne délivre ni certification ni avis juridique réglementaire. Revue juridique locale qualifiée avant toute affirmation d'applicabilité. Priorité proposée : banques, SFD, fintechs, institutions de paiement, assurance, opérateurs de services numériques et entreprises réglementées en UEMOA, puis CEMAC. Besoins à qualifier, pas de marché quantifié.

### Sources internes vérifiées au 20/12/2026

- [Catalogue commercial canonique](../commercial-offerings/README.md) et [extensions du 20 décembre](../commercial-offerings/extensions-2026-12-20.md), [PR #80 fusionnée](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/80) : neuf SKU COMP-OFFER-001–009 et leurs prix/coûts/SLA proposés.
- [WATCH #77](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/77), [Labs #78](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/78), [Meetups #79](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/79) fusionnées ; [backlog Labs #59](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/59).
- [PR #81 upstream](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/81) **ouverte lors de la préparation** : neuf pistes candidates, non intégrées à main, aucune contribution upstream confirmée.
- [Plan de mobilisation PR #73](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/73), [plan d'exécution](../governance/execution-plan-pr72-2026-12.md) ; [Finance & Banking BP #134](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/134), [catalogue Finance #138](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/138). Ce sont des référentiels internes, pas des preuves de demande.

## 2. Modèle d'offre et économie unitaire

Prix et coûts canoniques inchangés. JP = jour-personne, estimation de charge à 100 kFCFA/JP sur la quote-part ingénierie/revue/pilotage ; coûts directs comprennent déjà cette charge (ne pas la facturer une seconde fois). Les coûts de spécialistes externes et autres charges ne deviennent pas automatiquement des JP OSEF. Les durées ne sont pas des JP calendaires.

| Code / SKU / issue | Offre | Métier | Prix kFCFA | Coût kFCFA | Marge kFCFA | Taux | JP proxy | Mois modèle |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A / COMP-OFFER-001 / [#27](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/27) | Compliance Assessment | ADVISE | 3 000 | 1 500 | 1 500 | 50 % | 12,5 | 1 |
| R / COMP-OFFER-002 / [#28](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/28) | Regulatory Mapping | ADVISE | 2 500 | 1 200 | 1 300 | 52 % | 7 | 1 |
| I / COMP-OFFER-003 / [#29](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/29) | AI Governance Assessment | ADVISE | 4 000 | 2 000 | 2 000 | 50 % | 17 | 1 |
| G / COMP-OFFER-004 / [#30](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/30) | GRC Platform Integration | BUILD | 12 000 | 7 000 | 5 000 | 41,67 % | 60 | 2 |
| P / COMP-OFFER-005 / [#31](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/31) | Compliance as Code | BUILD | 8 000 | 4 500 | 3 500 | 43,75 % | 40 | 1 |
| C / COMP-OFFER-006 / [#32](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/32) | Cloud Compliance | BUILD | 6 000 | 3 000 | 3 000 | 50 % | 27 | 1 |
| E / COMP-OFFER-007 / [#33](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/33) | Evidence Automation | BUILD | 10 000 | 6 000 | 4 000 | 40 % | 53 | 2 |
| M / COMP-OFFER-008 / [#34](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/34) | Managed Compliance | OPERATE | 2 000 | 1 100 | 900 | 45 % | 9,5 | 1 |
| T / COMP-OFFER-009 / [#35](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/35) | Compliance Academy | ADVISE | 3 000 | 1 200 | 1 800 | 60 % | 10 | 1 |

- ADVISE : assessment, mapping, gouvernance IA et Academy forment l'entrée ; cadrage des risques, matrice exigences/contrôles, limites, rapport, restitution.
- BUILD : intégration GRC, policy-as-code, conformité cloud, collecte de preuves ; devis sur périmètre et recette, tests, documentation et transfert. Ne pas inclure une extension sans chiffrage.
- OPERATE : 2 M FCFA HT/mois pour 30 contrôles déjà intégrés, 2 sources et 1 environnement, 12 mois proposés ; onboarding/extensions sur devis ; horaires ouvrés 8 h–18 h GMT, P1 accusé 2 h ouvrées et plan 1 j ouvré, P2 4 h, P3 1 j, rapport le 5e j ouvré du mois suivant. Aucun engagement 24/7 ni délai de résolution garanti. Garde-fou : ne vendre qu'après recette du périmètre et capacité d'exploitation nommée.
- SLA des huit autres offres : #27/28 rapport/matrice 10 j après prérequis, #29 15 j, #30/31/32/33 blocage accusé 4 h ouvrées et garantie corrective 30 j selon conditions respectives, #35 planning 3 j après commande et bilan/attestations 5 j. Préserver le détail et les exclusions du [catalogue étendu](../commercial-offerings/extensions-2026-12-20.md).
- Facturation proposée pour A,R,I,G,P,C,E : 40 % lancement, 40 % livraison, 20 % le mois suivant ; pour M mensuelle, T 50 % + 50 % agrégés au mois. Aucun financement d'équipement client non budgété. Revalider acompte, sécurité contractuelle, taxes et devise pour chaque devis.

## 3. Trois scénarios financiers 2027

Tous les montants de synthèse ci-dessous sont en **millions FCFA HT**, arrondis à 0,01 M. Les tableaux mensuels et le CSV associé sont en kFCFA non arrondis. Les résultats sont des marges de gestion avant impôt et financement, pas un résultat comptable certifié.

| Indicateur | prudent | central | ambitieux |
| --- | --- | --- | --- |
| CA | 33 | 83 | 124 |
| Coûts directs | 16,1 | 44 | 67,1 |
| Marge brute | 16,9 | 39 | 56,9 |
| Taux marge brute | 51,21 % | 46,99 % | 45,89 % |
| Charges fixes annuelles | 7,8 | 12 | 19,2 |
| Lancement ponctuel | 1 | 1,5 | 2 |
| Solde d'exploitation prévisionnel | 8,1 | 25,5 | 35,7 |
| Missions/projets/sessions ponctuels | 8 | 13 | 16 |
| Mois-clients OPERATE | 3 | 10 | 16 |
| MRR décembre | 2 | 4 | 6 |
| Capital initial hypothétique | 4 | 7 | 12 |
| Encaissements 2027 | 33 | 83 | 123,5 |
| CA net des encaissements fin d'année | 0 | 0 | 0,5 |
| Trésorerie fin décembre | 12,1 | 32,5 | 47,2 |
| Trésorerie minimale fin de mois | 2,35 | 4,5 | 8,4 |
| Réserve cible (3 mois charges fixes) | 1,95 | 3 | 4,8 |
| Seuil CA annuel au mix modélisé | 17,18 | 28,73 | 46,2 |
| Seuil CA mensuel récurrent au mix modélisé | 1,27 | 2,13 | 3,49 |

### Volume et composition du CA

| SKU | Unité | prudent volume / CA M | central volume / CA M | ambitieux volume / CA M |
| --- | --- | --- | --- | --- |
| COMP-OFFER-001 | mission/projet/session | 2 / 6 | 3 / 9 | 2 / 6 |
| COMP-OFFER-002 | mission/projet/session | 2 / 5 | 2 / 5 | 2 / 5 |
| COMP-OFFER-003 | mission/projet/session | 1 / 4 | 1 / 4 | 2 / 8 |
| COMP-OFFER-004 | mission/projet/session | 0 / 0 | 1 / 12 | 2 / 24 |
| COMP-OFFER-005 | mission/projet/session | 0 / 0 | 1 / 8 | 1 / 8 |
| COMP-OFFER-006 | mission/projet/session | 1 / 6 | 1 / 6 | 2 / 12 |
| COMP-OFFER-007 | mission/projet/session | 0 / 0 | 1 / 10 | 2 / 20 |
| COMP-OFFER-008 | mois-client | 3 / 6 | 10 / 20 | 16 / 32 |
| COMP-OFFER-009 | mission/projet/session | 2 / 6 | 3 / 9 | 3 / 9 |

### Charges et capital (hypothèses, non dépenses engagées)

| Poste (kFCFA/mois sauf lancement) | prudent | central | ambitieux |
| --- | --- | --- | --- |
| Coordination | 250 | 350 | 550 |
| Acquisition | 150 | 250 | 400 |
| Lab/outillage | 100 | 150 | 250 |
| Administration | 100 | 150 | 250 |
| Réserve opérationnelle supposée consommée | 50 | 100 | 150 |
| Total mensuel | 650 | 1000 | 1600 |
| Lancement : juridique | 300 | 450 | 600 |
| Lancement : outils | 300 | 450 | 600 |
| Lancement : documentation/formation | 250 | 350 | 500 |
| Lancement : communication | 150 | 250 | 300 |
| Total ponctuel janvier | 1000 | 1500 | 2000 |

Ces enveloppes sont des allocations incrémentales proposées : inscrire chaque dépense dans un WBS centre de coût/mission ; éliminer les doublons avec Finance et autres domaines, distinguer acquisition, R&D et réalisation client. Les JP des Labs/Meetups/upstream ne sont pas inclus dans les JP facturables et doivent être planifiés dans les heures non facturables ; aucun coût R&D ne doit être imputé deux fois. Pas de subvention, découvert, emprunt ni capital réel confirmé.

### Sensibilités

Test de stress sans changer les SKU : décalage de **tous** les encaissements de 1 mois et hausse des coûts directs de 20 % ; charges fixes inchangées. Prix −10 % est un test de sensibilité séparé, pas une autorisation de remise. Trésorerie de fin de mois uniquement : risque intra-mensuel supplémentaire. 

| Indicateur (M FCFA) | prudent | central | ambitieux |
| --- | --- | --- | --- |
| Résultat si prix −10 % | 4,8 | 17,2 | 23,3 |
| Résultat si coûts directs +20 % | 4,88 | 16,7 | 22,28 |
| Trésorerie minimale si retard seul | 0,2 | 0,8 | -3,1 |
| Stress combiné : trésorerie minimale | -0,1 | -0,18 | -5,08 |
| Stress combiné : trésorerie décembre | 6,28 | 16,1 | 24,98 |
| Stress combiné : capital additionnel pour réserve cible | 2,05 | 3,18 | 9,88 |
| Capital total cible sous stress | 6,05 | 10,18 | 21,88 |

Les trois scénarios présentent un solde mensuel négatif en stress combiné. Ne pas lancer sans trésorerie sécurisée, échéanciers signés et contrôle hebdomadaire des encaissements ; ne pas utiliser la marge brute comme trésorerie. Les réserves calculées n'incluent ni fiscalité ni risques liés aux autres domaines OSEF.

## 4. Planning mensuel 2027 et capacité mutualisée

Code des projets dans la section 2. Chaque lettre correspond à un démarrage ; pour M chaque occurrence correspond à un mois-client actif (pas un nouveau contrat). G et E durent deux mois et sont livrés le mois suivant le démarrage. Les autres livraisons et recettes sont supposées dans le mois. Les coûts et JP sont répartis uniformément pendant la réalisation ; CA et coûts directs de gestion reconnus à la livraison, indépendamment des flux ; coûts directs décaissés pendant la réalisation. Recettes 40/40/20 ou mensuelles selon section 2. Cette simplification de gestion n'est pas une règle comptable.
Prudent : M octobre–décembre (1 client après C de mai). Central : 1 client de juin–septembre (après G), 2 d'octobre–décembre (après E). Ambitieux : 1 client mai–juillet (après G/P), 2 août–septembre (après E), 3 octobre–décembre (après G). Existence, recette et éligibilité réelle de ces clients non confirmées. Aucun CA de 2028 comptabilisé.

### Prudent

| Mois | Démarrages / M actifs | Livrés / M | CA k | Coûts directs k | Encaissements k | Coûts payés k | Tréso k | JP COMP | JP FIN | JP total | Cap. facturable |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Jan | — | — | 0 | 0 | 0 | 0 | 2 350 | 0 | 0 | 0 | 40 |
| Fév | A | A | 3 000 | 1 500 | 2 400 | 1 500 | 2 600 | 12,5 | 5 | 17,5 | 40 |
| Mar | R | R | 2 500 | 1 200 | 2 600 | 1 200 | 3 350 | 7 | 6 | 13 | 40 |
| Avr | T | T | 3 000 | 1 200 | 3 500 | 1 200 | 5 000 | 10 | 6 | 16 | 40 |
| Mai | C | C | 6 000 | 3 000 | 4 800 | 3 000 | 6 150 | 27 | 10 | 37 | 40 |
| Juin | I | I | 4 000 | 2 000 | 4 400 | 2 000 | 7 900 | 17 | 8 | 25 | 40 |
| Juil | — | — | 0 | 0 | 800 | 0 | 8 050 | 0 | 16 | 16 | 40 |
| Août | R | R | 2 500 | 1 200 | 2 000 | 1 200 | 8 200 | 7 | 11 | 18 | 40 |
| Sep | — | — | 0 | 0 | 500 | 0 | 8 050 | 0 | 14 | 14 | 40 |
| Oct | TM | TM | 5 000 | 2 300 | 5 000 | 2 300 | 10 100 | 19,5 | 16 | 35,5 | 40 |
| Nov | AM | AM | 5 000 | 2 600 | 4 400 | 2 600 | 11 250 | 22 | 11 | 33 | 40 |
| Déc | M | M | 2 000 | 1 100 | 2 600 | 1 100 | 12 100 | 9,5 | 19 | 28,5 | 40 |

### Central

| Mois | Démarrages / M actifs | Livrés / M | CA k | Coûts directs k | Encaissements k | Coûts payés k | Tréso k | JP COMP | JP FIN | JP total | Cap. facturable |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Jan | — | — | 0 | 0 | 0 | 0 | 4 500 | 0 | 5 | 5 | 80 |
| Fév | AR | AR | 5 500 | 2 700 | 4 400 | 2 700 | 5 200 | 19,5 | 12 | 31,5 | 80 |
| Mar | IT | IT | 7 000 | 3 200 | 7 300 | 3 200 | 8 300 | 27 | 17 | 44 | 80 |
| Avr | GA | A | 3 000 | 1 500 | 8 000 | 5 000 | 10 300 | 42,5 | 12 | 54,5 | 80 |
| Mai | T | GT | 15 000 | 8 200 | 8 400 | 4 700 | 13 000 | 40 | 22 | 62 | 80 |
| Juin | PM | PM | 10 000 | 5 600 | 10 800 | 5 600 | 17 200 | 49,5 | 29 | 78,5 | 80 |
| Juil | CM | CM | 8 000 | 4 100 | 8 400 | 4 100 | 20 500 | 36,5 | 28 | 64,5 | 80 |
| Août | EM | M | 2 000 | 1 100 | 7 200 | 4 100 | 22 600 | 36 | 24 | 60 | 80 |
| Sep | M | EM | 12 000 | 7 100 | 6 000 | 4 100 | 23 500 | 36 | 31 | 67 | 80 |
| Oct | MMR | MMR | 6 500 | 3 400 | 8 000 | 3 400 | 27 100 | 26 | 40 | 66 | 80 |
| Nov | MMA | MMA | 7 000 | 3 700 | 6 900 | 3 700 | 29 300 | 31,5 | 33 | 64,5 | 80 |
| Déc | MMT | MMT | 7 000 | 3 400 | 7 600 | 3 400 | 32 500 | 29 | 33 | 62 | 80 |

### Ambitieux

| Mois | Démarrages / M actifs | Livrés / M | CA k | Coûts directs k | Encaissements k | Coûts payés k | Tréso k | JP COMP | JP FIN | JP total | Cap. facturable |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Jan | — | — | 0 | 0 | 0 | 0 | 8 400 | 0 | 11 | 11 | 112 |
| Fév | ARTCE | ARTC | 14 500 | 6 900 | 16 200 | 9 900 | 13 100 | 83 | 23 | 106 | 112 |
| Mar | GI | EI | 14 000 | 8 000 | 14 300 | 8 500 | 17 300 | 73,5 | 25 | 98,5 | 112 |
| Avr | P | GP | 20 000 | 11 500 | 14 000 | 8 000 | 21 700 | 70 | 29 | 99 | 112 |
| Mai | CM | CM | 8 000 | 4 100 | 10 800 | 4 100 | 26 800 | 36,5 | 36 | 72,5 | 112 |
| Juin | EMT | MT | 5 000 | 2 300 | 10 200 | 5 300 | 30 100 | 46 | 37 | 83 | 112 |
| Juil | M | EM | 12 000 | 7 100 | 6 000 | 4 100 | 30 400 | 36 | 44 | 80 | 112 |
| Août | GMM | MM | 4 000 | 2 200 | 10 800 | 5 700 | 33 900 | 49 | 50 | 99 | 112 |
| Sep | MMT | GMMT | 19 000 | 10 400 | 11 800 | 6 900 | 37 200 | 59 | 48 | 107 | 112 |
| Oct | MMMA | MMMA | 9 000 | 4 800 | 10 800 | 4 800 | 41 600 | 41 | 59 | 100 | 112 |
| Nov | MMMI | MMMI | 10 000 | 5 300 | 9 800 | 5 300 | 44 500 | 45,5 | 58 | 103,5 | 112 |
| Déc | MMMR | MMMR | 8 500 | 4 500 | 8 800 | 4 500 | 47 200 | 35,5 | 67 | 102,5 | 112 |

### Capacité et arbitrage inter-domaines

| Indicateur | prudent | central | ambitieux |
| --- | --- | --- | --- |
| Ingénieurs mutualisés (hyp.) | 20 | 20 | 28 |
| JP facturables/mois/personne | 2 | 4 | 4 |
| Capacité facturable mensuelle | 40 | 80 | 112 |
| JP COMP annuels | 131,5 | 373,5 | 575 |
| JP Finance annuels (#134) | 122 | 286 | 487 |
| JP combinés annuels | 253,5 | 659,5 | 1 062 |
| Pic COMP JP/mois | 27 | 49,5 | 83 |
| Pic combiné JP/mois | 37 | 78,5 | 107 |
| Marge restante au pic (JP) | 3 | 1,5 | 5 |
| Mois au-delà de 42 JP combinés | 0 | 10 | 11 |

**Alerte de faisabilité** : le plan court PR #73 prévoit 20 ingénieurs × 6 h/semaine × 70 % = 84 h/semaine, soit 42 JP de 8 h sur quatre semaines pour *toutes* les activités productives. Ce n'est pas la capacité facturable de 80 JP/mois supposée dans Finance #134. À disponibilité inchangée, même le prudent ne peut être garanti : il laisse seulement 5 JP au pic pour le non-facturable et les autres domaines. Central dépasse 42 JP sur 10 mois, ambitieux sur 11. Le prudent suppose 2 JP facturables + 1 non facturable par ingénieur/mois (60 JP en tout) ; central/ambitieux, 4 + 2 (120/168 JP), donc une disponibilité totale moyenne de 6 h ou 12 h/semaine sur 4 semaines, distincte de l'hypothèse 70 % productive. L'ambitieux exige en plus 8 ingénieurs supplémentaires effectivement disponibles. Les charges Finance sont reprises à l'identique du scénario homologue, pas une seconde équipe. Aucun scénario n'intègre les autres domaines (COSS, AI, Digital Workplace, etc.) ; la capacité libre au pic n'est donc pas une disponibilité confirmée.

Avant chaque signature : registre unique ressources/compétences/heures par semaine, disponibilité individuelle consentie, arbitrage global des contrats et contributions, WBS unique par lot, pilote et suppléant, astreintes ouvrées documentées, recalcul du reste à faire. Geler les démarrages dès qu'une ressource dépasse sa capacité ; redimensionner le scénario ou décaler les projets. Le modèle central est une **cible conditionnelle**, non un plan ferme.

## 5. Stratégie commerciale et portefeuille 2027

Proposition : construire un registre de 50 organisations (30 UEMOA, 20 CEMAC) avec besoin vérifiable, source officielle datée, secteur, pays, fonction décisionnaire, SKU et maturité, sans collecte de données personnelles non nécessaires. Dédupliquer avec Finance #134/#138 et CRM OSEF ; les opportunités communes ont un responsable, une seule valeur commerciale et une seule capacité, même si plusieurs SKU composent un devis.

| Segment à qualifier | Décideurs par fonction | Cas d'usage / entrée | Suite possible |
| --- | --- | --- | --- |
| Banques / institutions de paiement | Direction conformité, risques, DSI, RSSI | Assessment, mapping, KYC/KYB interopérable, preuves | GRC, Evidence, Managed ; lot Finance séparé |
| Fintechs / SFD | DG, CTO, conformité | Contrôles continus et gouvernance IA | Policy-as-code, cloud, Managed |
| Assurance | Risques, audit interne, DSI | Inventaire exigences, preuves, IA | GRC, Evidence |
| Cloud / SI réglementés | DSI, RSSI, exploitation, audit | Compliance as Code, Cloud Compliance | Managed, Academy |
| Autorités et organismes professionnels | Direction SI, supervision, juridique | Academy, démonstrations sur données synthétiques | Mission de cadrage, sans présumer marché ni mandat |

Pipeline hypothétique central : 50 organisations → 30 qualifiées sur preuves → 20 entretiens autorisés → 15 propositions → 8 clients gagnés ; 13 livraisons ponctuelles + 2 clients OPERATE en décembre peuvent nécessiter plusieurs missions/client ; conversions et délais sont objectifs de test, pas des données observées. Aucune attribution personnelle ni compte contacté. Valeur pondérée = montant HT de l'opportunité unique × probabilité du stade (cibles : identifié 0 %, qualifié 10 %, diagnostic 25 %, proposition 50 %, négociation 75 %, signé 100 %). Ne compter comme CA réalisé que le service accepté ; devis signés distincts des encaissements.

| Étape | Critère de passage | Responsable à désigner |
| --- | --- | --- |
| Sourcing / déduplication | source officielle, besoin hypothétique, compte unique | ADVISE / veille |
| Qualification | problème confirmé, décideur, budget/délai, autorisation de contact | ADVISE / commercial |
| Diagnostic & proposition | périmètre, données, licence, juridique, WBS, SLA, marge et capacité | Solutions Engineer + finance |
| Contractualisation | contrat, acompte, conformité achats et confidentialité | pilotage / juridique |
| Livraison / recette | tests, preuves, rapport, acceptation écrite | BUILD |
| Exploitation / renouvellement | service accepté, transfert, capacité et SLA approuvés | OPERATE |

## 6. Exécution, compétences et différenciation

| Trimestre | Jalons proposés | Critère de sortie |
| --- | --- | --- |
| T1 | Valider modèle et capacité ; cartographier prospects ; prioriser 8 Labs/6 Meetups historiques ; industrialiser assessment/mapping ; démarrer diagnostics | revue coûts/SLA, datasets synthétiques, démonstration testée |
| T2 | GRC/policy-as-code/cloud, premières recettes et transition OPERATE après éligibilité | recette documentée, contrôles reproductibles, transfert |
| T3 | Evidence automation, documentation de référence, extension Managed conditionnelle | validation sécurité et qualité, mesures d'usage et charge |
| T4 | Renouvellement, Academy, bilan commercial et upstream, BP 2028 | CA/encaissement/marges réconciliés, feedback, capacité et pipeline validés |

Compétences proposées : ADVISE (conformité, standards, risques, architecture et avant-vente ; juridique externe qualifié), BUILD (GRC, OPA/policy-as-code, cloud security, IAM, API, Python/CI et preuves), OPERATE (SRE, tickets, observabilité, sauvegarde, réponse et service). Affecter seulement après consentement et validation de disponibilité. Respecter séparation des fonctions : conception, implémentation, approbation, exploitation et contrôle qualité selon contexte. 

Labs et Meetups existants : réutiliser les extensions des PR #78/#79, y compris KYC/KYB fédéré, conformité continue, gouvernance IA, sécurité et preuves techniques, sans nouveau SKU ni nouveau Lab. Les démonstrations sont en sandbox, données entièrement synthétiques, sans identifiants, secrets ni corpus confidentiels. Les contributions upstream candidates de la PR #81 passent par validation licence/CLA, duplication, reproduction, tests et relecture, sans engagement au projet amont avant approbation.

## 7. Pilotage et garde-fous

| Indicateur | Cible de pilotage proposée, non résultat |
| --- | --- |
| Marge brute portefeuille | ≥ 40 % en base ; revue obligatoire sous 35 % par devis |
| Trésorerie | ≥ 3 mois de charges fixes, actualisation hebdomadaire avec stress |
| Capacité | aucun dépassement des heures confirmées y compris autres programmes ; seuil d'alerte 85 % avant signature |
| Pipeline | couverture ≥ 3× cible de CA restant sur opportunités qualifiées non dupliquées ; comparer pondéré et signé |
| Livraison | 100 % des recettes avec critères et preuves ; aucun défaut critique non arbitré |
| OPERATE | rapport mensuel dans le délai et suivi de chaque SLA contractuel ; pas d'indicateur inventé |
| Capitalisation | relecture PR, preuve reproductible, registre des versions/licences et statut upstream |
| Revue | hebdomadaire pipeline/cash/capacité ; mensuelle marge, P&L et portefeuille ; trimestrielle gate de scénario |

Risques : sous-charge commerciale → commencer prudent et confirmer la demande ; survente/capacité → portail unique et interdiction de double réservation ; retard de paiement → acompte/recette/relance contractualisée, suspendre démarrages ; baisse de marge → contrôle des coûts/avenants ; réglementation mal interprétée → sources officielles, version, juridiction et validation juridique ; fuite de données → minimisation, cloisonnement, DPA/contrat le cas échéant et gestion secrets ; dépendance upstream → versions, licences et alternatives ; conflit d'intérêts → autorisation employeur/engagements lorsque requis, séparation des moyens et données des employeurs/clients, aucune mention d'endossement institutionnel. Revue des licences pour chaque composant, notamment usage hébergé/commercial ; aucune équivalence « open source = conformité ».

## 8. Méthode, contrôle et décisions attendues

[CSV mensuel de référence](business-plan-2027-monthly.csv) : 36 lignes de données, séparateur point-virgule, kFCFA et JP décimaux. Colonnes start/deliver = codes ; coûts directs reconnus à réception, coûts payés pendant réalisation. Formules : CA = somme prix des prestations livrées + M ; marge brute = CA – coûts directs ; résultat de gestion = marge – 12×charges fixes – lancement ; trésorerie = capital + encaissements cumulés – décaissements directs cumulés – charges fixes cumulées – lancement ; JP = somme des charges unitaires réparties ; capacité combinée = JP COMP + Finance. Écart CA moins encaissements = solde net (peut inclure avances en cours d'année, pas une créance comptable). WIP = coûts payés cumulés moins coûts reconnus (hypothèse paiement simultané). Seuil de CA = charges fixes + lancement divisés par taux de marge du mix ; seuil mensuel = charges fixes / taux de marge du mix. Test de retard : tous flux de recettes décalés d'un mois ; test coût : ×1,2 des coûts directs payés/reconnus ; réserve additionnelle = max(0, objectif réserve – minimum de trésorerie stressée). Pas d'arrondis intermédiaires.

Décisions avant exécution : (1) valide/revoit le modèle et les SKU ; (2) confirme la capacité mutualisée et la règle de réservation ; (3) valide les enveloppes/coûts unitaires, financement, juridiction, taxes et contrats ; (4) valide le registre prospects dédupliqué sans contact et ses fonctions ; (5) désigne les pilotes ADVISE/BUILD/OPERATE et relecteurs ; (6) autorise explicitement le passage en prospection et les contributions externes. Gate de revue PR : lead offres, finance/contrôle de gestion, capacité des ingénieurs, juridique et sécurité. Aucune fusion automatique ni modification des tarifs dans ce document.
