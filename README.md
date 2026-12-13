# NIA1995.github.io

이상헌의 블로그와 포트폴리오 — https://nia1995.github.io

[Hugo](https://gohugo.io/)와 [Stack 테마](https://github.com/CaiJimmy/hugo-theme-stack)(Hugo 모듈로 불러옴)로 만든 사이트입니다.
[hugo-theme-stack-starter](https://github.com/CaiJimmy/hugo-theme-stack-starter) 템플릿에서 시작했습니다.

## 주소

- `/` — 블로그
- `/projects/` — 포트폴리오 (`static/projects/index.html`, 빌드 없이 그대로 복사되는 단독 HTML)
- `/Portfolio/` — 예전 포트폴리오 주소, `/projects/`로 리다이렉트

## 글 쓰기

`content/post/<글-주소>/index.md`를 만들고 커밋·푸시하면 GitHub Actions가 빌드해서 배포합니다.
대표 이미지는 같은 폴더에 넣고 front matter에 `image: cover.jpg`로 지정합니다.

## 로컬 미리보기

Git, Go, Hugo extended, Dart Sass가 필요합니다.

```
hugo server
```

## 구성

- `config/_default/` — 사이트 설정 (제목, 메뉴, 사이드바, 위젯)
- `assets/img/` — 블로그 아바타와 파비콘
- `static/` — 그대로 복사되는 파일 (포트폴리오, 이미지)
- `.github/workflows/deploy.yml` — master에 푸시하면 GitHub Pages로 배포 (Pages Source가 GitHub Actions여야 함)
- `.github/workflows/update-theme.yml` — 매일 테마를 최신 버전으로 갱신해 자동 커밋
