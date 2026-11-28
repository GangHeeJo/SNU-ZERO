---
# the default layout is 'page'
icon: fas fa-info-circle
order: 8
---

**SNU ZERO**는 서울대학교 자율주행 동아리 ZERO의 F1TENTH(RoboRacer) 레이싱 기록입니다.

1/10 크기 RC카에 LiDAR와 온보드 컴퓨터를 얹어, 사람의 개입 없이 트랙을 빠르고 안전하게 달리는 것을 목표로 합니다.

## 블로그 구성

| 섹터 | 내용 |
|---|---|
| [Racing Stack]({{ site.baseurl }}/stack/) | ZERO 차량의 자율주행 스택을 모듈별로 설명 |
| [Study]({{ site.baseurl }}/study/) | 부원들이 각자 공부하고 실험한 내용 |
| [Docs]({{ site.baseurl }}/docs/) | 신입 부원을 위한 교육자료 (순서대로) |
| [News]({{ site.baseurl }}/news/) | 대회, 모집, 활동 소식 |

## 다루는 것

- **위치추정** — 파티클 필터(MCL) 기반 LiDAR 위치추정
- **경로계획** — 최적화 레이스라인, 장애물 회피, 추월
- **제어** — Pure Pursuit와 차량 특성 보정
- **시뮬레이션** — f1tenth_gym 기반 시험과 sim-to-real 진단
- **학습 기반 주행** — 규칙 기반 제어 위에 얹는 강화학습
