# NIA1995.github.io

이상헌의 블로그와 포트폴리오 — https://nia1995.github.io

[Hugo](https://gohugo.io/)와 [Stack 테마](https://github.com/CaiJimmy/hugo-theme-stack)(Hugo 모듈로 불러옴)로 만든 사이트입니다.
[hugo-theme-stack-starter](https://github.com/CaiJimmy/hugo-theme-stack-starter) 템플릿에서 시작했습니다.

## 주소

- `/` — 블로그
- `/projects/` — 포트폴리오 (`static/projects/index.html`, 빌드 없이 그대로 복사되는 단독 HTML)
- `/Portfolio/` — 예전 포트폴리오 주소, `/projects/`로 리다이렉트

## 글 쓰기 · 프로필 수정

- **Pages CMS (추천):** https://app.pagescms.org 에 GitHub로 로그인 → 이 저장소 선택 → "글" / "프로필" 화면에서 수정. 저장하면 바로 커밋·배포됩니다. 설정은 `.pages.yml`.
- **직접 쓰기:** `새글-템플릿.md`를 복사해 `content/post/<영어-이름>.md`로 만들면 됩니다. 파일 이름이 글 주소(`/p/<영어-이름>/`)가 됩니다. 사진은 `static/images/`에 넣고 `/images/파일명`으로 씁니다.
- **프로필 직접 수정:** `config/_default/languages.yaml` (블로그 이름, 한 줄 소개, 이모지, 프로필 그림, 탭 아이콘). 프로필 그림은 포트폴리오에도 같이 반영됩니다.

## 로컬 미리보기

Git, Go, Hugo extended, Dart Sass가 필요합니다.

```
hugo server
```

## 구성

- `config/_default/` — 사이트 설정 (`languages.yaml` 프로필, `params.yaml` 테마, `menu.toml` 메뉴)
- `assets/img/` — 블로그 아바타와 파비콘
- `static/` — 그대로 복사되는 파일 (포트폴리오, 이미지)
- `.github/workflows/deploy.yml` — master에 푸시하면 GitHub Pages로 배포 (Pages Source가 GitHub Actions여야 함)
- `.github/workflows/update-theme.yml` — 매일 테마를 최신 버전으로 갱신해 자동 커밋
