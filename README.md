<div align="center">

<img src="assets/header.svg" alt="금교빈 — AI가 만든 결과를 직접 검증하고 책임지는 개발자" width="100%">

![SSAFY](https://img.shields.io/badge/SSAFY-16기_Python_트랙-1F6FEB?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-AI_·_Backend-6D28D9?style=for-the-badge)
[![Mail](https://img.shields.io/badge/Mail-mykyobin123@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mykyobin123@gmail.com)

</div>

> **참고** · 세 프로젝트 모두 구현 대부분은 AI 코딩 도구(Claude Code)가 했고, 제 몫은 **기획 · 판단 · 검증 기준**입니다. 프로젝트마다 "한 일 / 하지 않은 일 / 다음에 개선할 점"을 나눠 적었습니다.

## 🎯 프로젝트 한눈에

<table>
<tr>
<td width="33%" valign="top">

### 📞 안심피싱
**🏆 우수상** · 2026 금융 AI Challenge
4인 팀 · **AI 파트**

AI가 사기범 역할로 전화를 걸어 보이스피싱 대응을 훈련시키는 서비스

[제가 맡은 `ai/` 설명 →](https://github.com/2026-financial-ai-challenge/ai-challenge-Backend/blob/main/AI_README.md)<br>[팀 저장소](https://github.com/2026-financial-ai-challenge/ai-challenge-Backend)

</td>
<td width="33%" valign="top">

### 🏪 몬딱가게
제주 AI Agent 챌린지
3인 팀 · **기획 · 화면 · 배포 · 문서**

"우리 가게만 떨어졌나, 동네 전체가 떨어졌나"를 사장님이 혼자 확인

<sub>팀 저장소는 비공개 · 입상 기록 없음</sub>

</td>
<td width="33%" valign="top">

### ✨ StarTrace
SSAFY 개인 프로젝트 · 3일
**기획 · 답변 원칙**

별을 눌러 질문하면 문서 근거로 답하는 천문학 RAG 별지도

[저장소 →](https://github.com/mykyobin/StarTrace)

</td>
</tr>
</table>

## 📞 안심피싱 — 우수상 (수여: 신한은행 은행장)

[대회 페이지](https://daker.ai/public/hackathons/2026-finance-ai-challenge) · 주최 금융보안원 · 보이스피싱 대응훈련 아이디어를 제가 먼저 제안했습니다.
팀 저장소의 루트에는 README가 없어서, 제가 맡은 부분은 [`AI_README.md`](https://github.com/2026-financial-ai-challenge/ai-challenge-Backend/blob/main/AI_README.md)에 정리되어 있습니다(통화 한 건의 흐름, 지시문 구성, 시나리오).

| ✅ 제가 한 일 | ⛔ 제가 하지 않은 일 |
|:--|:--|
| 주제 제안 · `ai/` 패키지(시나리오 5편, 에이전트 규칙) 설계와 검증 · 백엔드 버그 원인 분석 문서 전달 | API · DB · 발신 · **리포트 채점 로직**(백엔드 팀원), 웹 화면(프론트 팀원) |

<details>
<summary><b>🔍 판단과 근거 보기</b></summary>

- **지연부터 측정**: 모델별 첫 응답이 1.9~15.7초였고 프롬프트를 줄여도 그대로여서, 병목을 코드가 아니라 모델 엔드포인트로 판단했습니다. 직접 만든 음성 파이프라인을 지우고 매니지드 음성 에이전트로 전환했습니다.
- **횟수 세기 규칙 폐기**: "거절 3번이면 경고" 규칙은 6번 거절해도 지켜지지 않았습니다. 모델이 횟수를 세지 못한다고 보고 직전 말만 보는 규칙으로 바꿨습니다.
- **녹취 분석**: 팀원·테스터 테스트 통화 78통의 녹취를 시나리오별로 분석했습니다.
- **조사 자료 제외**: 조사 자료를 프롬프트에 넣지 않았고, 실제 공황 위험이 있는 납치 시나리오는 제외했습니다.

</details>

🔧 **다음에 개선할 점** — 응답 지연이 약 2~4초로 목표 1초에 **미달**했습니다. 통화 중 실시간 안전 필터가 아직 없고, 채점 라벨 정확도를 사람 정답과 비교하지 못했습니다.

## 🏪 몬딱가게 — 제주 AI Agent 개발 챌린지

센터 PC에서 질문에 답하고 월별 매출 CSV를 올리면, 같은 동네·업종의 흐름과 같은 기간으로 견줘 한 장으로 보여 줍니다.

| ✅ 제가 한 일 | 🤝 팀이 정한 규칙 |
|:--|:--|
| 서비스 기획 · 화면 · 보고서 PNG · 원클릭 설치 · 매뉴얼 · 결과 맨 앞 판정 문장(방향까지만, 원인은 단정하지 않음) | 숫자는 코드가 계산 · 센터 데이터 값은 외부 AI로 보내지 않음 · 모든 출력은 반출 검사를 거침 |

**검증 (프로젝트 기준, 11/19)** · `manage.py test backend.tests` 240개 통과(건너뜀 4). 화면 결과를 독립 계산과 대조해 일치를 확인했습니다.

🔧 **다음에 개선할 점** — 구현을 대부분 AI 코딩 도구가 했고 당시 코드 리뷰가 충분하지 않았습니다.

## ✨ StarTrace — 천문학 RAG 별지도

[저장소](https://github.com/mykyobin/StarTrace) · 별을 눌러 질문하면 한국어 위키백과와 NASA 문서에서 근거를 찾아 답합니다.

- **원칙**: 답변에 실제로 인용한 근거만 제목·원문 링크로 보여 주고, 문서에 없으면 추측하지 않고 "확인되지 않습니다"라고 답하게 설계했습니다.
- **검증 장치**: LLM을 호출하지 않는 테스트 50개, 호출마다 사용량·비용 기록.

🔧 **다음에 개선할 점** — 답변 품질을 정답 세트로 측정하지 못했습니다. 화면과 서버 코드는 AI 코딩 도구가 작성했습니다.

## 🧰 기술

| 구분 | 기술 |
|:--|:--|
| **직접 코딩** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) |
| **학습 중** | ![Django](https://img.shields.io/badge/Django-학습_중-092E20?style=for-the-badge&logo=django&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-학습_중-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Vue](https://img.shields.io/badge/Vue-학습_중-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white) |
| **SSAFY에서 배움** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) |
| **사용** | ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) |

> 프로젝트(안심피싱·몬딱가게·StarTrace)는 AI 코딩 도구로 구현했고, 저는 **기획 · 검증 · 판단**을 맡았습니다. 직접 코딩할 수 있는 기술은 Python입니다.

## 📚 지금 공부 중

- SSAFY 교육과정 기본기 복습 · 정보처리기사 · SQLD
- Vite로 JavaScript · Vue 실습 중, Node.js는 써 본 수준
- 자격: ADsP (2026.03 취득)
- 매일 기록: [daily-study](https://github.com/mykyobin/daily-study)

<img src="assets/footer.svg" alt="" width="100%">
