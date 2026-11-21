# MagicRecoil Wiki

[v0.3.0-alpha.2](https://github.com/minjae9010/MagicRecoil/releases/tag/v0.3.0-alpha.2) · Paper 1.21.4+ · Java 21+ · MagicSpells 4.0-Beta-17+

기존 총기에 시점 반동을 연결하는 안내입니다. **설치 → 반동 규칙 → 총기 연결 → 실제 테스트** 순서로 읽으세요.

Relative camera recoil for existing MagicSpells guns. Follow **installation → recoil rules → integration → acceptance testing**.

기존 총기에 헤드샷·방향·거리별 피해를 적용하고 파티클 발사체와 빔을 연동할 수 있습니다. 단발 발사 주문은 클릭 쿨다운을 개별 설정할 수 있습니다.

Configure headshots and directional or distance-based damage for existing particle projectiles and beams. Single-shot spells can set their own click cooldown.

<!-- toc:start -->
## 목차

- [바로 시작 / Start here](#바로-시작--start-here)
- [문서 지도 / Documentation map](#문서-지도--documentation-map)
- [사용 전에 / Before deployment](#사용-전에--before-deployment)
<!-- toc:end -->

## 바로 시작 / Start here

- **처음 설치:** [설치와 첫 발사](KO-Getting-Started)
- **수평이 안 움직임:** [수평 반동 진단](KO-Troubleshooting#수평-반동이-없음)
- **반동 숫자 이해:** [계산식과 패턴](KO-Recoil-Logic)
- **우클릭 연사·좌클릭 줌:** [설정과 파이먼 연결](KO-Aiming#우클릭-자동-사격)
- **Right-click fire / left-click zoom:** [Controls and setup](EN-Aiming#right-click-automatic-fire)
- **English:** [Documentation home](EN-Home)

## 문서 지도 / Documentation map

| 목적 / Goal | 한국어 | English |
| --- | --- | --- |
| 문서 안내 / Documentation | [문서 안내](KO-Home) | [Documentation](EN-Home) |
| 설치와 첫 발사 / Getting started | [설치와 첫 발사](KO-Getting-Started) | [Getting started](EN-Getting-Started) |
| 반동 계산과 수평 규칙 / Recoil logic | [반동 계산과 수평 규칙](KO-Recoil-Logic) | [Recoil logic](EN-Recoil-Logic) |
| 설정 전체 표 / Configuration | [설정 전체 표](KO-Configuration) | [Configuration](EN-Configuration) |
| 기존 총기 연결 / Gun integration | [기존 총기 연결](KO-Integration) | [Gun integration](EN-Integration) |
| 명중·피해 / Hit detection and damage | [명중 설정과 파티클·빔 연동](KO-Hit-Detection) | [Hit settings and particle/beam integration](EN-Hit-Detection) |
| 단발 클릭 / Single-shot clicks | [쿨다운과 단발 예제](KO-Integration#단발-클릭-간격) | [Cooldown and single-shot example](EN-Integration#single-shot-click-timing) |
| 조준과 입력 한계 / Aiming and input limits | [조준과 입력 한계](KO-Aiming) | [Aiming and input limits](EN-Aiming) |
| 기존 총기 구현 비교 / Existing gun plugin comparison | [기존 총기 구현 비교](KO-Input-Comparison) | [Existing gun plugin comparison](EN-Input-Comparison) |
| 증상별 문제 해결 / Troubleshooting | [증상별 문제 해결](KO-Troubleshooting) | [Troubleshooting](EN-Troubleshooting) |
| 검증 결과와 테스트 / Testing | [검증 결과와 테스트](KO-Testing) | [Testing](EN-Testing) |
| 내부 구조와 패킷 / Architecture | [내부 구조와 패킷](KO-Architecture) | [Architecture](EN-Architecture) |
| 개발과 배포 / Development | [개발과 배포](KO-Development) | [Development](EN-Development) |


## 사용 전에 / Before deployment

실험 버전입니다. 서버 패킷만으로 프레임 단위 카메라 보간을 보장하지 않습니다. 탄약·재장전 조건은 기존 총기에서 유지하고 [검증 결과와 체크리스트](KO-Testing)를 확인하세요.

Experimental: server packets do not guarantee frame-level camera interpolation. Preserve ammunition/reload checks and complete [acceptance testing](EN-Testing).

[프로젝트 소개](KO-Overview) · [Project overview](EN-Overview) · [GitHub repository](https://github.com/minjae9010/MagicRecoil) · [Releases](https://github.com/minjae9010/MagicRecoil/releases)
