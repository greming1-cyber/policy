# policy

아이앤에스랩스가 만드는 **여러 앱의 공개 정책 문서**(개인정보처리방침·이용약관·데이터 삭제 안내 등)를
GitHub Pages로 게시하는 공용 저장소입니다. 스토어 등록·심사, 앱 안의 「처리방침·약관」 링크가 이 주소를 씁니다.

- 저장소: `greming1-cyber/policy` (Public, GitHub Pages: **main 브랜치 / (root)**)
- 첫 화면: https://greming1-cyber.github.io/policy/

## 폴더 규칙

앱마다 **소문자 하위 폴더 하나**를 둡니다. 폴더 이름이 곧 주소의 일부라 한 번 정하면 바꾸지 않습니다.

```
policy/
├─ index.html          앱 목록 + 사업자 정보
├─ .nojekyll           Jekyll 처리 끔 (파일을 받은 그대로 게시)
├─ README.md
└─ <앱>/
   ├─ index.html       앱 소개 + 문서 링크 + 문의 + 사업자 정보
   ├─ privacy.html     개인정보처리방침
   ├─ terms.html       이용약관 (있을 때)
   └─ delete-data.html 데이터 삭제 안내 (있을 때)
```

게시 주소 형식: `https://greming1-cyber.github.io/policy/<앱>/<파일>`

| 앱 | 폴더 | 주소 | 원본 |
|---|---|---|---|
| RUNCATCH (마라톤 접수 준비) | `runcatch/` | https://greming1-cyber.github.io/policy/runcatch/ | runCatch 저장소 `html/` — `tools/publish-pages.sh`가 허용 목록만 복사 |
| poom (시험관 투약·일정) | — | https://greming1-cyber.github.io/poom-policy/ | 기존 `poom-policy` 저장소 그대로 (여기로 옮기지 않음 — 앱·스토어에 이미 등록된 주소) |

## 문서를 고칠 때

- **원본은 각 앱 저장소에 있습니다.** 여기서 직접 고치지 말고 앱 저장소에서 고친 뒤 게시 스크립트로 다시 올립니다
  (RUNCATCH: 앱 저장소에서 `sh tools/publish-pages.sh --dry-run` → `sh tools/publish-pages.sh`)
- 앱 안의 문구와 이 문서가 같아야 합니다. 시행일도 함께 바꿉니다
- `[확인 필요: …]` 자리가 남은 문서는 올리지 않습니다 (RUNCATCH 스크립트가 멈춥니다)

## 앱 추가 절차

1. `<앱>/` 폴더를 만들고 `index.html`을 둡니다 — 기존 `runcatch/index.html`을 본떠 소개·문서 링크·문의·사업자 정보 푸터를 채웁니다
2. 루트 `index.html`의 앱 목록에 한 줄 추가합니다
3. 이 README의 표에 한 줄 추가합니다
4. 앱 저장소의 게시 스크립트가 `<앱>/` 아래로만 복사하게 합니다 (다른 앱 폴더를 건드리지 않게)
5. 커밋·push → 몇 분 뒤 비로그인 창에서 주소가 열리는지 확인합니다

## 사업자 정보

상호 아이앤에스랩스 · 대표자 이성호 · 사업자등록번호 377-59-00849 · 통신판매업 신고번호 제2026-수원권선-0930호 · app-mng@naver.com
