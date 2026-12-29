---
kind: "personal"
tier: "featured"
order: 11
title: "Railway Duty"
summary: "関西を舞台に、貨車の連結から貨物の引き渡しまでを体験する貨物列車運転シミュレーター"
period: {"start": "2026-12"}
role: "ゲーム企画・運転シミュレーションの設計と開発"
stack: ["Unreal Engine 5.9", "C++"]
platforms: ["desktop"]
cover: "/projects/railway-duty/01-Kyoto-Freight.jpg"
images: [{"src": "/projects/railway-duty/01-Kyoto-Freight.jpg", "alt": "京都貨物駅で始まる乗務"}, {"src": "/projects/railway-duty/02-Driving-Desk.jpg", "alt": "EF510の運転台とブレーキハンドル"}, {"src": "/projects/railway-duty/04-Osaka.jpg", "alt": "大阪付近を走行中"}]
links: [{"label": "ベータ版を入手 · Windows / macOS", "url": "https://kimuj5090.itch.io/rail-duty"}, {"label": "プレイ映像", "url": "https://www.youtube.com/watch?v=45W72IYLtHU"}]
metrics: [{"value": "7駅", "label": "ベータ版のEF510で乗り入れ可能な貨物駅"}, {"value": "42通り", "label": "往路と復路を別に数えた発着の組み合わせ"}, {"value": "9科目", "label": "入換から荷傷み防止までを学ぶ研修課程"}]
code: "EJ106"
status: {"label": "ベータ公開中", "tone": "go"}
---

## 京都貨物駅から始まる乗務

吹田貨物駅行きの仕事を選び、EF510を後退させて貨車を連結します。無線で出発進路を要請し、信号が変わったら旅客列車も走る本線へ。吹田で貨物を引き渡すと、運転成績に応じた手当を受け取り、その駅で次の仕事を選べます。

## 積み荷に合わせたブレーキ操作

連結時の衝撃、加減速による前後の揺れ、曲線でかかる横方向の力を別々に計算し、貨物ごとに許容値を設けました。壊れやすい荷物を運ぶときは、早めにブレーキをかけ始めて徐々に効かせます。研修では時速15kmまで加速した後、損傷率を0.10%以内に抑えて停車する練習ができます。

## 公開ベータ版と開発版

掲載画像は関西の鉄道網を4分の1の縮尺で再現した公開ベータ版0.2.0のものです。開発版0.4.0では貨物駅を16駅に増やし、給与と昇進の仕組みを導入しました。敦賀で波模様の塗装を買うために、敦賀行きの仕事を選ぶ楽しみもあります。塗装と運転室の小物は機関車の号機ごとに保存されます。
