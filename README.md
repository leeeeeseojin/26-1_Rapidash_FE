# KW Space

> 평면도에서 빈 강의실을 확인하고 바로 예약하는 광운대학교 강의실 예약 서비스

멋쟁이사자처럼 14기 토이프로젝트 프론트엔드 · 2026.04 ~ 06

[화면 보기](https://kw-space.vercel.app/main) · [팀 저장소](https://github.com/KWU-Rapidash/Rapidash_FE)

## 서비스

1. **고르기**: 날짜, 시간, 층을 선택합니다.
2. **확인하기**: 평면도에서 예약 가능한 강의실과 예약된 강의실을 색으로 구분합니다.
3. **예약하기**: 강의실을 누르고 정보를 확인한 뒤 신청합니다.

## 화면

| 강의실 현황 | 예약 확인 |
| :---: | :---: |
| <img src="docs/images/floor-map.png" width="260" alt="평면도에 강의실 예약 현황이 색으로 표시된 화면"> | <img src="docs/images/reservation.png" width="260" alt="날짜, 강의실, 시간을 확인하고 예약을 신청하는 모달"> |

<sub>예시 데이터로 실행해 캡처한 화면입니다.</sub>

## 본인 역할 ([leeeeeseojin](https://github.com/leeeeeseojin))

**강의실 예약 메인 화면**을 맡았습니다.

| 영역 | 한 일 |
| --- | --- |
| 조건 선택 | 날짜·시간·층 드롭다운, 지난 시간대 선택 방지 |
| 인터랙티브 평면도 | SVG 평면도와 강의실 ID 연결, 예약 상태별 색상 표시, 예약된 강의실 선택 방지 |
| 예약 흐름 | 예약 신청·확정 모달 UI와 예시 데이터 기반 상태 흐름 |

로그인, 회원가입, 학생 인증, 비밀번호 재설정, 마이페이지는 다른 팀원들이 주로 구현했습니다.

## 기술

React 19 · React Router 7 · Vite · SVG · CSS · Vercel

## 실행

```bash
pnpm install
pnpm dev
```
