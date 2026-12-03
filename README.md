# 멀티 에이전트 협업 파이프라인 (Claude Code, Pro 구독용)

자료 조사원 → 초안 작성자 → 팩트체커 → 최종 검수자가 차례로 작업하고, 반려되면 최대 3번 고칩니다.

## 사용
Claude 앱의 Code에서 이 폴더(또는 저장소)를 열고:

    /pipeline proposal 20대 대상 구독형 밀키트 서비스 기획서
    /pipeline marketing 친환경 텀블러 신제품 런칭 캠페인
    /pipeline code_review src/app.py 리뷰해줘

결과: `output/날짜-제목/final.md`

## 어디서 실행하나
| 방법 | 실행 위치 | 핸드폰 | PC 꺼져도 | 결과 저장 |
|---|---|---|---|---|
| PC에서 직접 | 내 PC | X | X | PC 폴더 |
| A. Remote Control | 내 PC | O | X | PC 폴더 |
| B. 클라우드 | Claude 클라우드 | O | O | GitHub (자동 push) |

## 에이전트 수정
`.claude/agents/`(역할), `.claude/skills/pipeline/SKILL.md`(순서). 
B에서 수정했다면 PC 폴더에서 "GitHub에서 최신 내용 받아와줘(git pull)"라고 하면 똑같이 맞춰집니다.
