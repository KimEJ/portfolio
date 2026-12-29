---
kind: "personal"
tier: "featured"
order: 10
title: "OpenJTD · rjtd & Nihime"
summary: "이치타로 문서 형식을 분석해 만든 오픈소스 Rust 엔진 rjtd와 일본어 워드프로세서 Nihime"
role: "JTD 형식 분석, rjtd 엔진 및 Nihime 개발"
stack: ["Rust", "WebAssembly", "CFB/OLE"]
platforms: ["web", "desktop"]
cover: "/projects/openjtd/editor.png"
images: [{"src": "/projects/openjtd/editor.png", "alt": "Nihime에서 세로쓰기로 연 일본어 문서"}, {"src": "/projects/openjtd/writing-ja.png", "alt": "한자에 읽는 법을 달고 두 자리 숫자를 가로로 배치한 세로쓰기 본문"}]
links: [{"label": "웹에서 Nihime 실행", "url": "https://openjtd.github.io/nihime/"}, {"label": "Nihime 소스", "url": "https://github.com/OpenJTD/nihime"}, {"label": "rjtd 소스", "url": "https://github.com/OpenJTD/rjtd"}, {"label": "OpenJTD 명세", "url": "https://github.com/OpenJTD/spec"}]
metrics: [{"value": "4종", "label": "JTD·ODT 읽기·편집·저장, JTT·JTTC 불러오기"}, {"value": "12개 이상", "label": "OpenJTD의 기술과 공개 명세를 직·간접적으로 활용한 외부 오픈소스 프로젝트"}, {"value": "4개 환경", "label": "브라우저, Windows, macOS, Linux에서 실행"}]
code: "EJ105"
status: {"label": "오픈소스 공개", "tone": "go"}
---

## 오래된 이치타로 문서를 다시 편집하려면

일본어 워드프로세서 이치타로로 쓴 문서에서 글자만 꺼내면 한자 옆의 작은 글씨가 어느 단어의 발음인지 알기 어렵습니다. OpenJTD에서는 실제 파일에서 확인한 구조와 아직 검증 중인 해석을 구분해 명세로 공개하고, Rust 엔진 **rjtd**에서 본문과 문서 배치 정보를 분석합니다.

## 브라우저와 데스크톱에서 쓰는 Nihime (二姫)

rjtd를 바탕으로 만든 워드프로세서입니다. 파일을 서버로 보내지 않고 열어 원본과 편집 결과를 비교할 수 있습니다. 세로쓰기 문장에서 한자 옆에 후리가나를 달거나 두 자리 숫자만 가로로 놓을 수 있습니다. JTD와 ODT로 저장하고 PDF로 내보낼 수 있습니다.

이치타로와 글꼴이나 페이지 나눔, 개체 위치가 달라질 수 있습니다. 암호로 보호된 문서는 지원하지 않습니다.

## 공개한 명세가 다른 제품에 쓰인 과정

**ibisOffice**는 OpenJTD의 RFC 0003과 0009를 참고해 [JTD 읽기 기능](https://github.com/ibisjp/ibis-office/blob/v0.8.14/crates/ibis-jtd/src/lib.rs)을 독립적으로 구현했습니다. [v0.8.10부터](https://github.com/ibisjp/ibis-office/issues/80#issuecomment-7256565630) 사용자는 이치타로 문서를 읽기 전용으로 열거나 DOCX로 변환해 원본을 유지한 채 편집할 수 있습니다.

**Weavon**은 여러 문서 형식을 변환하는 Rust 도구입니다. 개발팀은 [OpenJTD를 비롯한 세 프로젝트의 공개 자료](https://github.com/weavon/weavon/blob/v0.3.3/plugins/packs/regional/NOTICE.md)를 참고해 [JTD 리더](https://github.com/weavon/weavon/blob/v0.3.3/plugins/packs/regional/src/jtd/mod.rs)를 직접 작성했습니다. 이 리더는 본문과 문서 속성을 읽어 다른 형식으로 변환할 수 있도록 Weavon의 공통 문서 구조로 옮깁니다.

**KUKAN**은 데이터 카탈로그에서 문서 검색과 원본 미리보기를 각각 어떻게 구현할지 검토했습니다. 검색용 [TypeScript 추출기](https://github.com/kukan-project/kukan/blob/main/apps/worker/src/pipeline/interpret/document/legacy/jtd.ts)는 RFC 0003을 바탕으로 만들고 [공공기관 문서 5건으로 rjtd와 추출 결과를 비교](https://github.com/kukan-project/kukan/blob/main/docs/adr/en/051-ichitaro-text-extraction.md)했습니다. 미리보기에는 홋카이도·사이타마현·도쿠시마현이 공개한 [서식 24건으로 두 뷰어를 비교한 뒤](https://github.com/kukan-project/kukan/blob/main/docs/adr/en/077-ichitaro-original-on-ibis-office.md) 표의 선과 여러 시트를 더 충실하게 표시한 ibisOffice를 채택했습니다.

## 소스 코드와 검증 자료의 활용

- [EZPZ File JTD](https://github.com/ezpzfile/ezpzfile-jtd/blob/main/NOTICE)는 OpenJTD와 Tika-JTD의 공개 연구를 참고해 브라우저에서 JTD를 열고 편집·저장하는 워드프로세서를 개발했습니다.
- [Shiki Platform](https://github.com/imanect-labs/shiki-platform/blob/main/docs/jtd/fork-policy.md)은 OpenJTD를 자체 저장소로 포크해 `rjtd-core`로 파일 구조를 읽고 본문을 분석합니다.
- [Qolédé](https://github.com/qolede/qolede/blob/main/docs/changes/7131.md)는 OpenJTD의 JTD 표본과 참조 PDF를 대조해 후리가나가 한자보다 길 때 글자 간격을 조정하고 회귀 테스트를 추가했습니다.
- [pdfcook](https://github.com/oyh1428/pdfcook)은 rjtd의 WebAssembly 모듈을 이용해 브라우저에서 JTD를 PDF로 변환하는 실험 기능을 구현했습니다.
- [Tika-JTD](https://github.com/KHiyowa/Tika-JTD)는 OpenJTD의 코드와 분석 자료를 바탕으로 검색·RAG용 문서 파서를 Kotlin/JVM으로 구현했습니다.
- [jtdlib](https://github.com/omote-masahito/jtdlib)는 공개한 RFC와 Rust 구현을 참고해 Python으로 독립 개발한 JTD 리더입니다.

## JTD 지원을 이어받은 배포판과 도구

- **ibisOffice**를 기반으로 만든 [soraneDocs](https://github.com/sorane-dev/docs/blob/sorane/docs/jtd-preview.md)는 JTD 문서의 표 배치를 개선했습니다. [Zenith Office](https://github.com/dwiwoho/Zenith-Office/blob/v0.8.10/crates/ibis-jtd/src/lib.rs)와 [XMMTR Office](https://github.com/xmmtr/ibis-office/releases/tag/v0.8.14-xmmtr.1)도 JTD 읽기 기능을 담은 자체 배포판을 내놓았습니다.
- [EZPZ File MCP](https://github.com/ezpzfile/ezpzfile-mcp/blob/main/mcp/src/jtd.ts)는 EZPZ File JTD 엔진으로 AI 에이전트가 이치타로 문서를 읽고 Word나 PDF로 변환할 수 있게 합니다.
- [Tika-JTD Docker](https://github.com/KHiyowa/tika-jtd-docker/blob/main/Dockerfile)는 Tika-JTD 파서를 Apache Tika 서버에 포함해 컨테이너로 실행할 수 있게 합니다.

공개 라이선스와 활용 근거를 확인한 프로젝트 7개와 위 배포판·도구 5개를 합산했습니다. 단순 복제본과 중복 사례는 제외했습니다.
