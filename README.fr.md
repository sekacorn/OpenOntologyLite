# OpenOntologyLite

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Une boîte à outils légère et exécutable de contrats sémantiques, pour rendre le sens métier portable entre modèles, agents, bases de données et fournisseurs.**

> Ce document est un résumé traduit du [README](README.md) anglais ; en cas de divergence, la version anglaise fait foi. Dernière synchronisation : 2026-12-21. Les améliorations de locuteurs natifs sont les bienvenues.

Beta · Apache-2.0 · Python 3.11 à 3.13 · Dernière version : [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/)

## Présentation

OpenOntologyLite permet de définir et de valider les entités, relations, actions, permissions et charges de travail d'IA d'une organisation. Il répond à une question concrète : une organisation peut-elle déplacer son savoir opérationnel d'un système à l'autre sans reconstruire le sens de son métier ? Il se limite à la validation et à la transformation déterministes de contrats ; il n'exécute pas d'actions, ne décide pas des autorisations et ne fait pas d'inférence générale.

Ce projet fait partie de l'écosystème [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) et s'utilise aussi seul. Linux of AI est un projet indépendant, ni affilié à la Linux Foundation, ni approuvé, ni parrainé par elle.

## Fonctionnalités

- Ontologies YAML et JSON chargées avec des analyseurs sûrs ; entités, propriétés, relations, actions, permissions et préconditions typées
- Validation structurelle et sémantique avec des codes stables lisibles par machine ; validation d'instances d'entités et contrôle des contrats d'action sans les exécuter
- JSON canonique déterministe et empreintes SHA-256 ; analyse des cycles dans les relations et les propriétés de référence
- Export JSON-LD sans perte (OpenOntologyLite envelope), ainsi qu'exports JSON Schema 2020-12, Mermaid, documentation Markdown et différences
- AI System Maps : risque de chaque tâche, routes de modèles autorisées, revue humaine, escalade, audit et attentes de coût
- Fonctionnement entièrement local : ni télémétrie, ni appel réseau, ni base de données, serveur, compte cloud ou modèle d'IA

## Installation

```bash
python -m pip install openontologylite
```

## Démarrage rapide

```bash
openontology validate examples/customer_support.yaml
openontology inspect examples/customer_support.yaml
openontology digest examples/customer_support.yaml
openontology export-json-ld examples/customer_support.yaml --output build/customer-support.jsonld
openontology ai-map validate examples/ai_system_map/customer_support_ai.yaml
```

## Limites

- Pas de compatibilité complète avec RDF ou OWL, ni SPARQL, ni moteur d'inférence général.
- N'exécute pas d'actions et ne prend pas de décision finale d'autorisation ou d'application des politiques ; les préconditions ne sont que du texte déclaratif.
- Les AI System Maps documentent les contrôles prévus, mais n'exécutent ni routage, ni revue, ni audit, ni contrôle des coûts.
- L'export JSON Schema peut perdre une partie de la sémantique propre à l'ontologie ; la classification des différences est prudente et fondée sur des règles.
- Ce n'est pas une certification de conformité ; le format peut évoluer avant la 1.0.

## Sécurité

Aucun avis de sécurité n'a été publié.

Pour signaler une vulnérabilité, utilisez **Report a vulnerability** dans l'onglet Security (signalement privé de vulnérabilités de GitHub), et non une issue publique. Voir [SECURITY.md](SECURITY.md).

## Documentation complète (en anglais)

Les commandes, la configuration, l'API et la liste complète des limites figurent dans le [README](README.md) anglais.

## Licence

Distribué sous [Apache License 2.0](LICENSE).
