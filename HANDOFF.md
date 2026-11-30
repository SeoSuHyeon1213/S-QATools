# 인수인계 — QA 신고함 (S-QATools) (2026-11-30 작성)

> 교육기관 계정 만료에 대비해 작성한 인수인계 문서입니다. 사용법은 `README.md`, 게임 연결 방법은 `docs/ADD_GAME.md`에 있습니다.

## 한 줄 요약
게임 안에 「신고」 버튼을 달고, 들어온 신고를 관리자 페이지에서 접수 → 확인 → 수정 중 → 완료로 처리하는 도구입니다. Cloudflare Worker, D1, R2로 동작합니다.

## 환경
- GitHub: `https://github.com/SeoSuHyeon1213/S-QATools`
- 배포 주소: `https://s-qatools.giornogiobana1234.workers.dev` (`/admin`이 관리자 페이지)
- Cloudflare 리소스: Worker `s-qatools`, D1 `qatool`, R2 `qatool-shots`
- 비밀값은 `.dev.vars`(로컬 전용, git 제외)에 있습니다: `ADMIN_KEY`, `IP_SALT`. 운영 값은 `wrangler secret`으로 들어가 있습니다.

## 지금 상태 (2026-11-25 기준)
- 커밋하지 않은 변경 없음, origin과 동기화됨
- 마지막 수정: 새 게임을 추가할 때 "없는 프로젝트" 오류가 나던 문제
- 사용하는 곳: Wild Golem(`D:\Game\Wildgolem`)의 WebGL 빌드

## 남은 논의
- 게임 연결 주소를 localhost로만 둘지, 토큰이나 키로 보안 연결을 할지 검토하던 중이었습니다. 결론은 아직 없습니다.

## ⚠ 계정 이전 체크
- [ ] **Cloudflare 계정의 가입 이메일을 확인하세요.** 학교 이메일이라면 만료 전에 개인 이메일로 바꿔야 합니다. 그렇지 않으면 로그인과 비밀번호 재설정을 할 수 없게 됩니다.
- [ ] `.dev.vars`를 안전한 곳(비밀번호 관리자 등)에 백업하세요. 잃어버리면 `ADMIN_KEY`를 새로 만들어 `wrangler secret put`으로 다시 넣어야 합니다.
- [ ] 디스코드 알림 웹훅을 쓰고 있다면 그 디스코드 계정도 확인하세요.
