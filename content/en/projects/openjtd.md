---
kind: "personal"
tier: "featured"
order: 10
title: "OpenJTD · rjtd & Nihime"
summary: "I analyzed the Ichitaro file format and built rjtd, an open-source Rust engine, and Nihime, a Japanese word processor."
role: "Format research, rjtd engine and Nihime development"
stack: ["Rust", "WebAssembly", "CFB/OLE"]
platforms: ["web", "desktop"]
cover: "/projects/openjtd/editor.png"
images: [{"src": "/projects/openjtd/editor.png", "alt": "A Japanese document in vertical columns in Nihime"}, {"src": "/projects/openjtd/writing-ja.png", "alt": "Ruby annotations and horizontal digits within vertical text"}]
links: [{"label": "Launch Nihime", "url": "https://openjtd.github.io/nihime/"}, {"label": "Nihime source", "url": "https://github.com/OpenJTD/nihime"}, {"label": "rjtd source", "url": "https://github.com/OpenJTD/rjtd"}, {"label": "OpenJTD specification", "url": "https://github.com/OpenJTD/spec"}]
metrics: [{"value": "4 formats", "label": "Open, edit and save JTD and ODT. Import JTT and JTTC."}, {"value": "12+", "label": "External open-source projects using OpenJTD research or code directly or through other projects"}, {"value": "4 platforms", "label": "Nihime runs in browsers and on Windows, macOS and Linux"}]
code: "EJ105"
status: {"label": "Open source", "tone": "go"}
---

## Recovering more than the words

Extracting plain text from an old Ichitaro document can separate a pronunciation guide from the kanji it belongs to. I built **rjtd**, a Rust engine that examines both text and layout records. The OpenJTD specification distinguishes structures observed in files from interpretations still under investigation.

## Nihime (二姫) on desktop and web

Nihime is a word processor built on rjtd. You can compare the original pages with your edits without uploading the document. In vertical Japanese text, you can add pronunciation guides alongside kanji and set two digits horizontally within a column. Nihime saves JTD and ODT files and exports to PDF.

Fonts, page breaks and object positions can differ from Ichitaro. Password-protected files are unsupported.

## How three projects used the published research

**ibisOffice** used OpenJTD RFCs 0003 and 0009 to build its own [JTD reader](https://github.com/ibisjp/ibis-office/blob/v0.8.14/crates/ibis-jtd/src/lib.rs). [Since v0.8.10](https://github.com/ibisjp/ibis-office/issues/80#issuecomment-7256565630), users can open an Ichitaro file read-only or convert it to DOCX and edit the copy while keeping the original intact.

**Weavon**, a document converter written in Rust, drew on [format descriptions from OpenJTD and two other projects](https://github.com/weavon/weavon/blob/v0.3.3/plugins/packs/regional/NOTICE.md). Its developers wrote their own [JTD reader](https://github.com/weavon/weavon/blob/v0.3.3/plugins/packs/regional/src/jtd/mod.rs) to map text and metadata into the common document model that Weavon uses for conversion.

**KUKAN** took separate approaches to search and preview in its data catalog. The team based its [TypeScript text extractor](https://github.com/kukan-project/kukan/blob/main/apps/worker/src/pipeline/interpret/document/legacy/jtd.ts) on RFC 0003 and [compared its output with rjtd on five public-sector documents](https://github.com/kukan-project/kukan/blob/main/docs/adr/en/051-ichitaro-text-extraction.md). For previews, it [compared two viewers on 24 forms](https://github.com/kukan-project/kukan/blob/main/docs/adr/en/077-ichitaro-original-on-ibis-office.md) from Hokkaido, Saitama and Tokushima. It chose ibisOffice for its handling of table borders and multi-sheet documents.

## Reusing code and test documents

- [EZPZ File JTD](https://github.com/ezpzfile/ezpzfile-jtd/blob/main/NOTICE) drew on published research from OpenJTD and Tika-JTD to build a browser editor that opens, edits and saves JTD files.
- [Shiki Platform](https://github.com/imanect-labs/shiki-platform/blob/main/docs/jtd/fork-policy.md) maintains a fork of OpenJTD and uses `rjtd-core` to read file structures and tokenize text.
- [Qolédé](https://github.com/qolede/qolede/blob/main/docs/changes/7131.md) used OpenJTD samples and reference PDFs to correct kanji spacing when ruby text extends beyond the base characters, then added a regression test.
- [pdfcook](https://github.com/oyh1428/pdfcook) uses rjtd’s WebAssembly module for experimental JTD-to-PDF conversion in the browser.
- [Tika-JTD](https://github.com/KHiyowa/Tika-JTD) drew on OpenJTD code and format findings to implement a Kotlin/JVM parser for search and retrieval-augmented generation.
- [jtdlib](https://github.com/omote-masahito/jtdlib) is an independent Python reader informed by the public RFCs and Rust implementation.

## Distributions and tools that carry JTD support forward

- [soraneDocs](https://github.com/sorane-dev/docs/blob/sorane/docs/jtd-preview.md) built on **ibisOffice** and improved table layout in JTD documents. [Zenith Office](https://github.com/dwiwoho/Zenith-Office/blob/v0.8.10/crates/ibis-jtd/src/lib.rs) and [XMMTR Office](https://github.com/xmmtr/ibis-office/releases/tag/v0.8.14-xmmtr.1) also ship their own editions with the ibisOffice JTD reader.
- [EZPZ File MCP](https://github.com/ezpzfile/ezpzfile-mcp/blob/main/mcp/src/jtd.ts) uses the EZPZ File JTD engine to let AI agents read Ichitaro documents and convert them to Word or PDF.
- [Tika-JTD Docker](https://github.com/KHiyowa/tika-jtd-docker/blob/main/Dockerfile) packages the Tika-JTD parser with Apache Tika Server in a container.

The count includes seven projects with verified open-source licenses and documented use of OpenJTD, plus these five distributions and tools. It excludes unchanged forks and counts each project once.
