<img src="https://www.sgdsn.gouv.fr/files/styles/ds_image_paragraphe/public/files/Notre_Organisation/logo_anssi.png" alt="ANSSI logo" height="128">

## French Cybersecurity Agency (ANSSI)

[![badge_repo](https://img.shields.io/badge/ANSSI--FR-tamarin--parser-white)](https://github.com/ANSSI-FR/tamarin-parser)
[![category_badge_doctrinal](https://img.shields.io/badge/category-doctrinal-%23e9c7e7)](https://github.com/ANSSI-FR#types-de-projets)
[![openess_badge_C](https://img.shields.io/badge/code.gouv.fr-published-orange)](https://documentation.ouvert.numerique.gouv.fr/les-parcours-de-documentation/ouvrir-un-projet-num%C3%A9rique/#niveau-ouverture)

*This projet is managed by [ANSSI](https://cyber.gouv.fr/). To find out more, you can go to the [page](https://cyber.gouv.fr/enjeux-technologiques/open-source/) (in French) dedicated to the ANSSI open source strategy. You can also click on the badges above to learn more about their meaning*

## Tamarin Parser

This repository contains the support material for the article published at Computer Security Foundations 2025.

*Formal analysis on random nonce misuse in cryptographic protocols*, G. Avoine, T. Claverie, S. Delaune.

It is composed of three main parts:
- A parser for Tamarin files, that allows recovering and rewriting the Abstract Syntax Tree of .spthy files (folder *parser*);
- Models of protocols used in the study (folder *study*);
- A server to configure the analysis and sumarizes the results for a given model (folder *server*).

The server and models are tightly linked to the original goal of the study, namely the study of random misgeneration in cryptographic protocols.
However, the Tamarin parser has been conceived to be independant of the study, so it could be repurposed for other types of analysis, from models modification to parsing of security proofs and attacks.


