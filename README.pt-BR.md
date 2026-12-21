# OpenOntologyLite

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Português (Brasil)</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Kit leve e executável de contratos semânticos para tornar o significado de negócio portável entre modelos, agentes, bancos de dados e fornecedores.**

> Este documento é um resumo traduzido do [README](README.md) em inglês; em caso de divergência, vale a versão em inglês. Última sincronização: 2026-12-21. Melhorias de falantes nativos são bem-vindas.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Versão mais recente: [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/)

## Visão geral

OpenOntologyLite serve para definir e validar as entidades, relacionamentos, ações, permissões e cargas de trabalho de IA de uma organização. Ele responde a uma pergunta prática: uma organização consegue mover seu conhecimento operacional entre sistemas sem reconstruir o significado do seu negócio? Ele apenas valida e transforma contratos de forma determinística; não executa ações, não decide autorizações nem faz inferência geral.

Este projeto faz parte do ecossistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) e pode ser usado de forma independente. Linux of AI é um projeto independente e não é afiliado, endossado nem patrocinado pela Linux Foundation.

## Recursos

- Ontologias em YAML e JSON carregadas com parsers seguros; entidades, propriedades, relacionamentos, ações, permissões e pré-condições tipados
- Validação estrutural e semântica com códigos estáveis legíveis por máquina; validação de instâncias de entidades e verificação de contratos de ação sem executá-las
- JSON canônico determinístico e digests SHA-256; análise de ciclos em relacionamentos e propriedades de referência
- Exportação JSON-LD sem perdas (OpenOntologyLite envelope), além de JSON Schema 2020-12, Mermaid, documentação em Markdown e diferenças
- AI System Maps: risco de cada tarefa, rotas de modelo permitidas, revisão humana, escalonamento, auditoria e expectativas de custo
- Funciona totalmente local: sem telemetria, chamadas de rede, banco de dados, servidor, conta em nuvem ou modelo de IA

## Instalação

```bash
python -m pip install openontologylite
```

## Início rápido

```bash
openontology validate examples/customer_support.yaml
openontology inspect examples/customer_support.yaml
openontology digest examples/customer_support.yaml
openontology export-json-ld examples/customer_support.yaml --output build/customer-support.jsonld
openontology ai-map validate examples/ai_system_map/customer_support_ai.yaml
```

## Limitações

- Não oferece compatibilidade completa com RDF ou OWL, nem SPARQL ou um motor de inferência geral.
- Não executa ações nem toma decisões finais de autorização ou aplicação de políticas; as pré-condições são apenas texto declarativo.
- Os AI System Maps documentam os controles pretendidos, mas não executam roteamento, revisão, auditoria nem controle de custos.
- A exportação para JSON Schema pode perder semântica específica da ontologia; a classificação de diferenças é conservadora e baseada em regras.
- Não é uma certificação de conformidade; o formato pode mudar antes da 1.0.

## Segurança

Nenhum aviso de segurança foi publicado.

Para relatar uma vulnerabilidade, use **Report a vulnerability** na aba Security (relato privado de vulnerabilidades do GitHub), não uma issue pública. Veja [SECURITY.md](SECURITY.md).

## Documentação completa (em inglês)

Os comandos, a configuração, a API e a lista completa de limitações estão no [README](README.md) em inglês.

## Licença

Distribuído sob a [Apache License 2.0](LICENSE).
