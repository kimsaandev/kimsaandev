# kimsaan

**Forward Deployed Engineer** · [포트폴리오](https://kimsaan.com/) · [이력서](https://kimsaan.com/resume) · [English](https://github.com/kimsaandev/kimsaandev)

2016년부터 문화유산을 3D로 기록하고 관람객의 움직임에 반응하는 전시를 만들어 왔습니다. 박물관 운영팀과 함께 전시 현장의 문제를 파악하고, 필요한 소프트웨어를 직접 개발해 전시실에서 검증합니다.

지금은 대규모 언어 모델(LLM)과 검색 증강 생성(RAG)을 활용해 고증 자료를 찾고, 이를 바탕으로 [문화유산을 3D로 복원하는 방법](https://kimsaan.com/resume#research)을 연구합니다.

## 전시 현장에서 만든 시스템

### [Arthur 전시 통합 관제](https://kimsaan.com/work/arthur)

운영팀은 매일 아침 전시실을 돌며 PC와 프로젝터를 점검해야 했습니다. 한 화면에서 장비 상태를 확인하고 전시실별로 가동 시간을 예약할 수 있도록 관제 시스템을 설계하고 개발했습니다. React 대시보드와 Raspberry Pi 허브는 WebSocket으로 연결했고, 프로젝터는 PJLink로 제어했습니다.

### [백제의 빛, 미륵사 석등](https://kimsaan.com/work/lantern) · 국립익산박물관

관람객이 화면에서 석등을 한 층씩 쌓고 두 손을 모으면 불이 켜집니다. 석등을 조립하는 체험은 Unreal Engine으로 구현했습니다. Kinect로 양손의 위치를 추적하고, 두 손이 맞닿으면 조명이 켜지고 영상이 바뀌도록 Unity에서 제어했습니다.

## 공개 프로젝트

- **[Coloring Wall](https://github.com/kimsaandev/ColoringWall)** — 여러 관람객이 각자의 휴대폰으로 벽에 투사된 그림을 함께 색칠합니다.
- **[SlideSpout](https://github.com/kimsaandev/slide-spout)** — Windows에서 Spout을 통해 PowerPoint와 PDF 슬라이드를 MadMapper나 Resolume으로 전송합니다.
- **[Cloud Me 3D](https://github.com/kimsaandev/cloud-me-3d)** — 웹캠으로 관람객의 자세를 추적하고 Godot으로 몸의 윤곽을 닮은 구름이 떠오르는 장면을 만듭니다.

[프로젝트 문의](mailto:contact@kimsaan.com) · [LinkedIn](https://www.linkedin.com/in/jinsankim/) · [damda.live](https://damda.live/)
