# OpenOntologyLite

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.ar.md">العربية</a>
</p>

**Ein schlankes, ausführbares Werkzeug für semantische Verträge, das fachliche Bedeutung zwischen Modellen, Agenten, Datenbanken und Anbietern portabel macht.**

> Dieses Dokument ist eine übersetzte Zusammenfassung der englischen [README](README.md); maßgeblich ist die englische Fassung. Zuletzt abgeglichen: 2026-12-21. Verbesserungen von Muttersprachlern sind willkommen.

Beta · Apache-2.0 · Python 3.11 bis 3.13 · Neueste Version: [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/)

## Überblick

Mit OpenOntologyLite definieren und validieren Organisationen ihre Entitäten, Beziehungen, Aktionen, Berechtigungen und KI-Workloads. Es beantwortet eine praktische Frage: Kann eine Organisation ihr operatives Wissen zwischen Systemen verschieben, ohne die Bedeutung ihres Geschäfts neu aufzubauen? Es validiert und transformiert Verträge deterministisch; es führt keine Aktionen aus, trifft keine Autorisierungsentscheidungen und betreibt keine allgemeine Inferenz.

Dieses Projekt gehört zum Ökosystem [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) und ist auch einzeln nutzbar. Linux of AI ist ein unabhängiges Projekt und steht in keiner Verbindung zur Linux Foundation; es wird von ihr weder unterstützt noch gesponsert.

## Funktionen

- Ontologien in YAML und JSON, geladen mit sicheren Parsern; typisierte Entitäten, Eigenschaften, Beziehungen, Aktionen, Berechtigungen und Vorbedingungen
- Strukturelle und semantische Validierung mit stabilen, maschinenlesbaren Codes; Validierung von Entitätsinstanzen und Prüfung von Aktionsverträgen, ohne sie auszuführen
- Deterministisches kanonisches JSON und SHA-256-Digests; Zyklusanalyse für Beziehungen und Referenzeigenschaften
- Verlustfreier JSON-LD-Export (OpenOntologyLite envelope) sowie Exporte nach JSON Schema 2020-12, Mermaid, Markdown-Dokumentation und Diffs
- AI System Maps: Risiko je Aufgabe, erlaubte Modellrouten, menschliche Prüfung, Eskalation, Audit und Kostenerwartungen
- Läuft vollständig lokal: keine Telemetrie, keine Netzwerkaufrufe, keine Datenbank, kein Server, kein Cloud-Konto und kein KI-Modell nötig

## Installation

```bash
python -m pip install openontologylite
```

## Schnellstart

```bash
openontology validate examples/customer_support.yaml
openontology inspect examples/customer_support.yaml
openontology digest examples/customer_support.yaml
openontology export-json-ld examples/customer_support.yaml --output build/customer-support.jsonld
openontology ai-map validate examples/ai_system_map/customer_support_ai.yaml
```

## Grenzen

- Keine vollständige RDF- oder OWL-Kompatibilität, kein SPARQL und keine allgemeine Inferenz-Engine.
- Führt keine Aktionen aus und trifft keine abschließenden Autorisierungs- oder Durchsetzungsentscheidungen; Vorbedingungen sind nur deklarativer Text.
- AI System Maps dokumentieren vorgesehene Kontrollen, führen aber kein Routing, keine Prüfung, kein Audit und keine Kostenkontrolle aus.
- Der Export nach JSON Schema kann ontologiespezifische Semantik verlieren; die Einstufung von Änderungen ist regelbasiert und vorsichtig.
- Keine Compliance-Zertifizierung; das Format kann sich vor 1.0 noch ändern.

## Sicherheit

Es wurden keine Sicherheitshinweise veröffentlicht.

Melden Sie eine Schwachstelle über **Report a vulnerability** im Security-Tab (private Schwachstellenmeldung von GitHub), nicht über ein öffentliches Issue. Siehe [SECURITY.md](SECURITY.md).

## Vollständige Dokumentation (Englisch)

Befehle, Konfiguration, API und die vollständige Liste der Grenzen stehen in der englischen [README](README.md).

## Lizenz

Veröffentlicht unter der [Apache License 2.0](LICENSE).
