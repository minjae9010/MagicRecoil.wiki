# MagicRecoil Wiki

v0.3.0-alpha.3 · Paper 1.21.4+ · Java 21+ · MagicSpells 4.0-Beta-17+

MagicRecoil은 Minecraft에서 발사할 때 시점이 얼마나 움직이는지, 조준 중에 이동 속도가 어떻게 바뀌는지, 명중하면 어떤 효과가 발생하는지 주문별로 설정합니다.

Configure how the camera kicks when a player fires, how fast they move while aiming, and what happens when a shot hits.

<!-- toc:start -->
## 목차

- [바로 시작 / Start here](#바로-시작--start-here)
- [문서 지도 / Documentation map](#문서-지도--documentation-map)
- [사용 전에 / Before deployment](#사용-전에--before-deployment)
<!-- toc:end -->

## 바로 시작 / Start here

| 하고 싶은 일 / Goal | 한국어 | English |
| --- | --- | --- |
| 처음 설치하고 게임에서 확인 / Try a first shot | [설치와 첫 발사](KO-Getting-Started) | [Getting started](EN-Getting-Started) |
| 한 발의 세기 바꾸기 / Adjust the kick | [예시로 읽는 설정](KO-Configuration#예시로-읽는-설정) | [Read a spell by example](EN-Configuration#read-a-spell-by-example) |
| 조준할 때 속도와 반동 조정 / Tune aim | [조준 속성](KO-Configuration#조준-속성) | [Aim settings](EN-Configuration#aim-settings) |
| 명중 피해와 헤드샷 조정 / Tune hit damage | [명중 속성](KO-Hit-Detection#데미지와-설정-범위) | [Hit properties](EN-Hit-Detection#damage-and-option-ranges) |
| 좌우 반동이 보이지 않음 / No sideways kick | [수평 반동 진단](KO-Troubleshooting#수평-반동이-없음) | [Troubleshooting](EN-Troubleshooting) |

## 문서 지도 / Documentation map

| 목적 / Goal | 한국어 | English |
| --- | --- | --- |
| 문서 안내 / Documentation | [문서 안내](KO-Home) | [Documentation](EN-Home) |
| 설치와 첫 발사 / Getting started | [설치와 첫 발사](KO-Getting-Started) | [Getting started](EN-Getting-Started) |
| 버전 호환 안내 / Version compatibility | [버전 호환 안내](KO-Compatibility) | [Version compatibility](EN-Compatibility) |
| 반동 계산과 수평 규칙 / Recoil logic | [반동 계산과 수평 규칙](KO-Recoil-Logic) | [Recoil logic](EN-Recoil-Logic) |
| 설정 속성 안내 / Spell settings | [설정 속성 안내](KO-Configuration) | [Spell settings](EN-Configuration) |
| 기존 총기 연결 / Gun integration | [기존 총기 연결](KO-Integration) | [Gun integration](EN-Integration) |
| 명중 판정과 적중 스펠 / Hit detection and callbacks | [명중 판정과 적중 스펠](KO-Hit-Detection) | [Hit detection and callbacks](EN-Hit-Detection) |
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
