---
name: pipeline
description: 자료 조사원 → 초안 작성자 → 팩트체커 → 최종 검수자 순서로 서브에이전트를 돌려 기획서, 마케팅 콘텐츠, 코드 리뷰 결과물을 만든다. 반려되면 피드백을 반영해 최대 3번까지 고친다.
argument-hint: "[proposal|marketing|code_review] 요청 내용"
---
# 멀티 에이전트 협업 파이프라인

요청: $ARGUMENTS

1. 작업 유형을 정하세요. 첫 단어가 `proposal`/`marketing`/`code_review`면 그것을 쓰고, 아니면 요청 내용으로 판단하세요.
2. `output/<YYYYMMDD-HHMM>-<짧은영문제목>/` 폴더를 만드세요. 이후 파일은 모두 이 폴더에 둡니다.
3. **researcher** 서브에이전트: 작업 유형, 요청, 저장 경로 `research.md`를 전달합니다.
4. **writer** 서브에이전트: `research.md`를 읽고 `draft_v1.md`를 쓰게 합니다.
5. 아래를 반복합니다 (버전 n = 1부터):
   a. **fact-checker** 서브에이전트: `draft_vn.md` 검증 → `factcheck_vn.md`
   b. **reviewer** 서브에이전트: 요청, `draft_vn.md`, `factcheck_vn.md` 평가 → 반려 시 `feedback_vn.md`
   c. 승인이면 반복을 멈춥니다.
   d. 반려이고 n < 4이면 **writer**에게 `draft_vn.md`, `feedback_vn.md`, `research.md`를 주고 `draft_v(n+1).md`를 쓰게 한 뒤 반복합니다.
   e. n = 4(수정 3회)에 도달하면 멈춥니다.
6. 마지막 초안을 `final.md`로 복사하세요.
7. 사용자에게 진행 로그(단계별 한 줄, 예: `🧐 검수: ↩️ 반려 (6/10)`), 최종 점수와 승인 여부, 남은 피드백, `final.md` 경로를 알려주세요.

8. 클라우드 세션(핸드폰 앱 등에서 GitHub 저장소로 시작한 세션)이면, 결과가 사라지지 않도록 `output/` 폴더를 git에 커밋하고 push 하세요. 사용자에게 GitHub에서 결과를 볼 수 있는 브랜치 이름을 알려주세요. 내 PC에서 실행 중이면 이 단계는 건너뜁니다.

서브에이전트 사이에는 긴 내용을 대화로 넘기지 말고 항상 파일 경로로 주고받으세요.
