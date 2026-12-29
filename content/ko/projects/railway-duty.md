---
kind: "personal"
tier: "featured"
order: 11
title: "Railway Duty"
summary: "일본 간사이에서 화차 연결부터 화물 인계까지 기관사의 한 근무를 체험하는 철도 시뮬레이터"
period: {"start": "2026-12"}
role: "게임 기획, 운행 시뮬레이션 설계 및 개발"
stack: ["Unreal Engine 5.9", "C++"]
platforms: ["desktop"]
cover: "/projects/railway-duty/01-Kyoto-Freight.jpg"
images: [{"src": "/projects/railway-duty/01-Kyoto-Freight.jpg", "alt": "교토화물역에서 시작하는 근무"}, {"src": "/projects/railway-duty/02-Driving-Desk.jpg", "alt": "EF510 운전대와 제동 레버"}, {"src": "/projects/railway-duty/04-Osaka.jpg", "alt": "오사카 구간 운행"}]
links: [{"label": "베타 다운로드 · Windows / macOS", "url": "https://kimuj5090.itch.io/rail-duty"}, {"label": "게임 영상", "url": "https://www.youtube.com/watch?v=45W72IYLtHU"}]
metrics: [{"value": "7개 역", "label": "베타에서 EF510으로 운행 가능한 화물역"}, {"value": "42개 경로", "label": "출발지와 도착지의 방향을 구분한 운송 경로"}, {"value": "9과목", "label": "입환부터 화물 보호까지 연습하는 중앙연수센터"}]
code: "EJ106"
status: {"label": "공개 베타", "tone": "go"}
---

## 교토화물역에서 첫 근무를 시작하면

배차표에서 스이타행 계약을 고르고 EF510을 후진시켜 화차를 연결합니다. 출발 진로를 무전으로 요청한 뒤 신호가 바뀌면 여객열차와 선로를 나눠 달립니다. 스이타에서 화물을 인계하면 운전 실적에 따라 수당을 받고 그 역에서 다음 계약을 고릅니다.

## 같은 구간도 화물에 따라 달라지는 운전

화차를 연결할 때의 충격, 가속과 제동에 따른 앞뒤 흔들림, 곡선에서의 쏠림을 나눠 계산하고 화물별로 허용치를 다르게 설정했습니다. 깨지기 쉬운 화물을 맡았다면 정차 지점에 닿기 전부터 제동력을 천천히 조절해야 합니다. 연수센터에서는 시속 15km까지 가속한 뒤 손상률 0.10% 이내로 정차하는 연습을 할 수 있습니다.

## 공개 베타와 개발판

위 화면은 간사이 철도망을 1/4 축척으로 구현한 공개 베타 0.2.0에서 촬영했습니다. 개발판 0.4.0에서는 운송망을 화물역 16곳으로 넓히고 급여와 승급을 도입했습니다. 쓰루가에서만 파는 파도 도색을 사려고 그쪽으로 가는 배차를 고를 수도 있습니다. 도색과 운전실 소품은 기관차 호기별로 저장됩니다.
