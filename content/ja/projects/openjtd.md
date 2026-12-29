---
kind: "personal"
tier: "featured"
order: 10
title: "OpenJTD · rjtd & Nihime"
summary: "一太郎の文書形式を解析し、オープンソースのRust製エンジンrjtdと日本語ワープロ「二姫」を開発しました。"
role: "文書形式の解析、rjtdとNihimeの開発"
stack: ["Rust", "WebAssembly", "CFB/OLE"]
platforms: ["web", "desktop"]
cover: "/projects/openjtd/editor.png"
images: [{"src": "/projects/openjtd/editor.png", "alt": "二姫で縦書きの文書を開いた画面"}, {"src": "/projects/openjtd/writing-ja.png", "alt": "漢字にルビを振り、2桁の数字を縦中横で組んだ本文"}]
links: [{"label": "ブラウザーで二姫を開く", "url": "https://openjtd.github.io/nihime/"}, {"label": "二姫のソース", "url": "https://github.com/OpenJTD/nihime"}, {"label": "rjtdのソース", "url": "https://github.com/OpenJTD/rjtd"}, {"label": "OpenJTD仕様書", "url": "https://github.com/OpenJTD/spec"}]
metrics: [{"value": "4形式", "label": "JTD・ODTは読み込み・編集・保存、JTT・JTTCは読み込みに対応"}, {"value": "12件以上", "label": "OpenJTDの技術や公開仕様を直接・間接に活用した外部のオープンソースプロジェクト"}, {"value": "4環境", "label": "ブラウザー、Windows、macOS、Linuxで動作"}]
code: "EJ105"
status: {"label": "ソース公開中", "tone": "go"}
---

## 一太郎の文書をもう一度編集するために

古い一太郎文書から文字だけを取り出すと、どの漢字に付いていたルビなのかが分からなくなることがあります。OpenJTDでは実際のファイルで確認した構造と検証中の仮説を分けて仕様書に記録し、Rust製のエンジン **rjtd** で本文とレイアウト情報を解析しています。

## デスクトップとブラウザーで使える二姫（Nihime）

rjtdを使った日本語ワープロです。文書をサーバーに送らずに開き、元のページと編集結果を見比べられます。縦書きの文章にルビを振ったり、2桁の数字を縦中横で組んだりできます。JTDとODTで保存でき、PDFにも書き出せます。

一太郎とはフォントや改ページ位置、オブジェクトの配置が異なる場合があります。パスワード付きの文書には対応していません。

## 公開した解析結果が他の製品でどう使われたか

**ibisOffice** はOpenJTDのRFC 0003と0009を参考に、[JTDの読み込み機能](https://github.com/ibisjp/ibis-office/blob/v0.8.14/crates/ibis-jtd/src/lib.rs)を独自に実装しました。[v0.8.10から](https://github.com/ibisjp/ibis-office/issues/80#issuecomment-7256565630)一太郎文書を読み取り専用で開くことも、原本を残したままDOCXに変換して編集することもできます。

**Weavon** はRust製の文書変換ツールです。開発チームは[OpenJTDを含む3つのプロジェクトの公開資料](https://github.com/weavon/weavon/blob/v0.3.3/plugins/packs/regional/NOTICE.md)を参考に、[JTDリーダー](https://github.com/weavon/weavon/blob/v0.3.3/plugins/packs/regional/src/jtd/mod.rs)を独自に実装しました。本文と文書のプロパティを読み取り、変換に使う共通の文書構造に移します。

**KUKAN** はデータカタログの検索と原本表示に、それぞれ別の仕組みを採用しました。検索用の[テキスト抽出処理](https://github.com/kukan-project/kukan/blob/main/apps/worker/src/pipeline/interpret/document/legacy/jtd.ts)はRFC 0003をもとにTypeScriptで実装し、[公的機関の文書5件でrjtdと抽出結果を比較](https://github.com/kukan-project/kukan/blob/main/docs/adr/jp/051-ichitaro-text-extraction.md)しました。原本表示には、北海道・埼玉県・徳島県の[公開様式24件で2つのビューアーを比較](https://github.com/kukan-project/kukan/blob/main/docs/adr/jp/077-ichitaro-original-on-ibis-office.md)したうえで、表の罫線や複数シートの表示に優れたibisOfficeを選びました。

## ソースコードと検証資料の活用

- [EZPZ File JTD](https://github.com/ezpzfile/ezpzfile-jtd/blob/main/NOTICE) はOpenJTDとTika-JTDの公開資料を参考に、ブラウザーでJTDを開いて編集・保存できるワープロを開発しました。
- [Shiki Platform](https://github.com/imanect-labs/shiki-platform/blob/main/docs/jtd/fork-policy.md) はOpenJTDを自らのリポジトリに取り込み、`rjtd-core` でファイル構造を読み、本文をトークンに分解しています。
- [Qolédé](https://github.com/qolede/qolede/blob/main/docs/changes/7131.md) はOpenJTDの検証用文書と参照PDFを照合し、ルビが親文字より長い場合の字間を修正して回帰テストを追加しました。
- [pdfcook](https://github.com/oyh1428/pdfcook) は、rjtdのWebAssemblyモジュールを使い、ブラウザー上でJTDをPDFに変換する実験的な機能を実装しています。
- [Tika-JTD](https://github.com/KHiyowa/Tika-JTD) は、OpenJTDのコードと解析結果をもとに、検索やRAG向けのパーサーをKotlin/JVMで実装しています。
- [jtdlib](https://github.com/omote-masahito/jtdlib) は、公開RFCとRust実装を参考に、Pythonで独自に開発されたJTDリーダーです。

## JTD対応を引き継いだ派生版とツール

- **ibisOffice** をベースにした [soraneDocs](https://github.com/sorane-dev/docs/blob/sorane/docs/jtd-preview.md) は、JTD文書の表のレイアウトを改善しました。[Zenith Office](https://github.com/dwiwoho/Zenith-Office/blob/v0.8.10/crates/ibis-jtd/src/lib.rs) と [XMMTR Office](https://github.com/xmmtr/ibis-office/releases/tag/v0.8.14-xmmtr.1) も、JTDの読み込み機能を備えた独自の配布版を公開しています。
- [EZPZ File MCP](https://github.com/ezpzfile/ezpzfile-mcp/blob/main/mcp/src/jtd.ts) はEZPZ File JTDのエンジンを使い、AIエージェントから一太郎文書を読み込んでWordやPDFに変換できるようにしています。
- [Tika-JTD Docker](https://github.com/KHiyowa/tika-jtd-docker/blob/main/Dockerfile) はTika-JTDパーサーを組み込んだApache Tikaサーバーをコンテナで実行できるようにしています。

オープンソースライセンスと活用の根拠を確認した7件に、上記の派生版とツール5件を加えました。単純な複製や重複は除いています。
