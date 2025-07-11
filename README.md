# Niger: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Niger's case law, which global-law reads at `niger/national/caselaw/`.

Decisions of the courts of Niger and of the international courts that judge its cases, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-supreme/`, `cour-de-cassation/`, `cour-d-etat/`, `cour-d-appel-*/`, ... `<année>/` | Decisions of the courts of Niger held by Juricaf | Juricaf (AHJUCAF), pseudonymised text |
| `ccja/<année>/` | OHADA Cour commune de justice et d'arbitrage judgments on appeals from courts of Niger | Juricaf (AHJUCAF); earlier rows from the Hugging Face OHADA CCJA corpus |
| `cour-de-justice-cedeao/<année>/` | ECOWAS Court of Justice judgments in cases involving Niger | courtecowas.org (judgment PDFs, text layer) |
| `cour-constitutionnelle/`, `conseil-constitutionnel-de-transition/` | Arrêts and avis of the Cour constitutionnelle (2001-2023) | former official site cour-constitutionnelle-niger.org, Internet Archive copies of its PDFs |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family, sexual offences, health, asylum) are left out. Text as published: Juricaf's text is the pseudonymised version it publishes.

Currently: 1,199 decisions from 1965-12-16 to 2025-07-11, 93.5% of the 1,283 published by these sources (juricaf 820; ccja_found 48; ccja_read 1323; ccja_total 1323; ccja_scaled 48; ecowas_cases 14; legacy_not_elsewhere {'national': 56, 'ccja': 28, 'cc': 317}); 72 held back (no text 19, family 19, minor 15, sexual offence 11, no decision date 4, health 2, no text layer 2). By court: Cour suprême (Niger) 434, Cour constitutionnelle (Niger) 279, Cour de cassation (Niger) 261, Cour commune de justice et d'arbitrage (OHADA) 75, Cour d'appel de Niamey (Niger) 53, Conseil constitutionnel de transition du Niger 37, Tribunal régional de Niamey (Niger) 22, Tribunal de première instance (Niger) 11, Cour d'appel de Zinder (Niger) 10, Cour de justice de la Communauté (CEDEAO) 10, Cour d'État (Niger) 5, Tribunal de grande instance hors classe de Niamey (Niger) 2.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
