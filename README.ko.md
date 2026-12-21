# OpenOntologyLite

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**비즈니스 의미를 모델, 에이전트, 데이터베이스, 벤더 사이에서 이식 가능하게 만드는 가볍고 실행 가능한 시맨틱 계약 도구.**

> 이 문서는 영어 [README](README.md)를 번역한 요약본이며, 내용은 영어판이 우선합니다. 마지막 동기화: 2026-12-21. 원어민의 번역 개선을 환영합니다.

Beta · Apache-2.0 · Python 3.11~3.13 · 최신 버전: [![openontologylite](https://img.shields.io/pypi/v/openontologylite.svg?label=openontologylite)](https://pypi.org/project/openontologylite/)

## 개요

OpenOntologyLite는 조직의 엔터티, 관계, 동작, 권한, AI 워크로드를 정의하고 검증합니다. 질문은 실용적입니다. 업무의 의미를 다시 만들지 않고도 조직의 업무 지식을 시스템 간에 옮길 수 있을까? 결정론적 검증과 계약 변환만 수행하며, 동작 실행, 권한 판단, 범용 추론은 하지 않습니다.

이 프로젝트는 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 생태계의 일부이며 단독으로도 사용할 수 있습니다. Linux of AI는 독립 오픈소스 프로젝트로, Linux Foundation과 제휴, 보증, 후원 관계가 없습니다.

## 기능

- 안전한 파서로 읽는 YAML·JSON 온톨로지, 타입이 지정된 엔터티, 속성, 관계, 동작, 권한, 선행 조건
- 안정적인 기계 판독 코드를 갖춘 구조·의미 검증, 엔터티 인스턴스 검증과 실행하지 않는 동작 계약 확인
- 결정론적 정규화 JSON과 SHA-256 다이제스트, 관계와 참조 속성의 순환 분석
- 무손실 JSON-LD 내보내기(OpenOntologyLite envelope)와 JSON Schema 2020-12, Mermaid, Markdown 문서, 변경 비교 내보내기
- AI System Map: 작업 위험도, 허용된 모델 경로, 사람의 검토, 에스컬레이션, 감사, 비용 기대치를 기록
- 완전한 로컬 동작: 텔레메트리, 네트워크 호출, 데이터베이스, 서버, 클라우드 계정, AI 모델이 필요 없음

## 설치

```bash
python -m pip install openontologylite
```

## 빠른 시작

```bash
openontology validate examples/customer_support.yaml
openontology inspect examples/customer_support.yaml
openontology digest examples/customer_support.yaml
openontology export-json-ld examples/customer_support.yaml --output build/customer-support.jsonld
openontology ai-map validate examples/ai_system_map/customer_support_ai.yaml
```

## 한계

- RDF나 OWL과의 완전한 호환성은 없으며 SPARQL이나 범용 추론 엔진도 없습니다.
- 동작을 실행하거나 최종 권한·정책 집행 결정을 내리지 않습니다. 선행 조건은 선언적인 텍스트일 뿐입니다.
- AI System Map은 의도한 통제를 기록할 뿐 라우팅, 검토, 감사, 비용 통제를 실행하지 않습니다.
- JSON Schema 내보내기에서는 온톨로지 고유의 의미가 손실될 수 있습니다. 변경 분류는 규칙 기반이며 보수적입니다.
- 규정 준수 인증이 아니며, 1.0 이전에 형식이 바뀔 수 있습니다.

## 보안

공개된 보안 권고가 없습니다.

취약점은 Security 탭의 **Report a vulnerability**(GitHub 비공개 취약점 보고)로 알려 주세요. 공개 issue는 사용하지 마세요. 자세한 내용은 [SECURITY.md](SECURITY.md)를 참고하세요.

## 전체 문서 (영어)

명령어, 설정, API, 전체 한계 목록은 영어 [README](README.md)를 참고하세요.

## 라이선스

[Apache License 2.0](LICENSE)을 따릅니다.
