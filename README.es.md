# OpenOntologyLite

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <strong>Español</strong> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Kit ligero y ejecutable de contratos semánticos para que el significado de negocio sea portable entre modelos, agentes, bases de datos y proveedores.**

> Este documento es un resumen traducido del [README](README.md) en inglés; en caso de diferencia, prevalece la versión en inglés. Última sincronización: 2026-12-21. Se agradecen mejoras de hablantes nativos.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Última versión: [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/)

## Resumen

OpenOntologyLite sirve para definir y validar las entidades, relaciones, acciones, permisos y cargas de trabajo de IA de una organización. Responde a una pregunta práctica: ¿puede una organización mover su conocimiento operativo entre sistemas sin reconstruir el significado de su negocio? Solo valida y transforma contratos de forma determinista; no ejecuta acciones, no decide autorizaciones ni hace inferencia general.

Este proyecto forma parte del ecosistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) y se puede usar por separado. Linux of AI es un proyecto independiente y no está afiliado, respaldado ni patrocinado por la Linux Foundation.

## Funciones

- Ontologías en YAML y JSON cargadas con analizadores seguros; entidades, propiedades, relaciones, acciones, permisos y precondiciones tipados
- Validación estructural y semántica con códigos estables legibles por máquina; validación de instancias de entidades y comprobación de contratos de acción sin ejecutarlas
- JSON canónico determinista y digests SHA-256; análisis de ciclos en relaciones y propiedades de referencia
- Exportación JSON-LD sin pérdidas (OpenOntologyLite envelope), además de JSON Schema 2020-12, Mermaid, documentación Markdown y diferencias
- AI System Maps: riesgo de cada tarea, rutas de modelo permitidas, revisión humana, escalado, auditoría y expectativas de coste
- Funciona totalmente en local: sin telemetría, llamadas de red, base de datos, servidor, cuenta en la nube ni modelo de IA

## Instalación

```bash
python -m pip install openontologylite
```

## Inicio rápido

```bash
openontology validate examples/customer_support.yaml
openontology inspect examples/customer_support.yaml
openontology digest examples/customer_support.yaml
openontology export-json-ld examples/customer_support.yaml --output build/customer-support.jsonld
openontology ai-map validate examples/ai_system_map/customer_support_ai.yaml
```

## Limitaciones

- No ofrece compatibilidad completa con RDF ni OWL, ni SPARQL ni un motor de inferencia general.
- No ejecuta acciones ni toma decisiones finales de autorización o aplicación de políticas; las precondiciones son solo texto declarativo.
- Los AI System Maps documentan los controles previstos, pero no ejecutan enrutamiento, revisión, auditoría ni control de costes.
- La exportación a JSON Schema puede perder semántica propia de la ontología; la clasificación de diferencias es conservadora y basada en reglas.
- No es una certificación de cumplimiento; el formato puede cambiar antes de la 1.0.

## Seguridad

No se ha publicado ningún aviso de seguridad.

Para informar de una vulnerabilidad, usa **Report a vulnerability** en la pestaña Security (informe privado de vulnerabilidades de GitHub), no un issue público. Consulta [SECURITY.md](SECURITY.md).

## Documentación completa (en inglés)

Los comandos, la configuración, la API y la lista completa de limitaciones están en el [README](README.md) en inglés.

## Licencia

Distribuido bajo la [Apache License 2.0](LICENSE).
