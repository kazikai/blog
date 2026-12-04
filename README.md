# blog

MkDocs Material 기반 개인 블로그. `main`에 push하면 GitHub Actions가 GitHub Pages로 배포한다.

## 로컬

```bash
uv sync
uv run mkdocs serve      # http://127.0.0.1:8000 (draft 글도 보임)
```

## 글 쓰기

`docs/blog/posts/YYYY-MM-DD-slug.md` 파일을 만든다.

```markdown
---
date: 2026-12-05
authors: [kazikai]
slug: my-post-slug   # 영문 URL
categories: [인사이트]
draft: true        # 공개할 때 지우기
---

# 제목

요약 한두 줄

<!-- more -->

본문
```

## 최초 배포 설정

1. GitHub에 `blog` 저장소 생성 후 push
2. Settings → Pages → Source: **GitHub Actions**
3. 다른 저장소 이름이나 커스텀 도메인을 쓰면 `mkdocs.yml`의 `site_url`, `repo_url` 수정
