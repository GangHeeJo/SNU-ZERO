# SNU ZERO 블로그

서울대학교 자율주행 동아리 ZERO의 F1TENTH(RoboRacer) 블로그입니다.
사이트: https://gangheejo.github.io/SNU-ZERO/

## 섹터

| 섹터 | 첫 번째 카테고리 | 내용 | 템플릿 |
|---|---|---|---|
| Racing Stack | `Racing Stack` | 동아리 차량 스택을 모듈별로 설명 | `_templates/racing-stack.md` |
| Study | `Study` | 각자 공부·실험한 내용 (작성자 표시) | `_templates/study.md` |
| Docs | `Docs` | 신입 교육자료, `order` 번호 순으로 정렬 | `_templates/docs.md` |
| News | `News` | 대회·모집·활동 소식 | `_templates/news.md` |

글 머리의 `categories:` **첫 번째 값**이 어느 탭에 나올지를 정합니다. 철자를 정확히 맞춰 주세요.

## 글 올리는 법

1. 해당 섹터 템플릿을 `_posts/YYYY-MM-DD-영문-제목.md`로 복사합니다.
2. 처음 쓰는 사람은 `_data/authors.yml`에 아이디를 등록하고, 글 머리에 `author: 아이디`를 적습니다.
3. 그림은 `assets/img/posts/<글-이름>/`에 넣고 `![설명](/assets/img/posts/<글-이름>/파일.png)`로 씁니다. 그림 바로 아랫줄에 `_캡션_`을 쓰면 캡션이 됩니다.
4. 브랜치에서 작업한 뒤 Pull Request를 보내 주세요. 검토 후 합치면 1~2분 뒤 사이트에 반영됩니다.

## 공개 전에 꼭 확인할 것

이 블로그는 전체 공개입니다.

- 실차 IP, 계정, 비밀번호, 공유기 정보 같은 내부 정보를 쓰지 않습니다.
- 다른 사람의 실명이나 얼굴이 나온 사진은 본인 동의 없이 올리지 않습니다.
- 사진은 위치 정보(EXIF)가 지워진 것을 씁니다.
- 대회 측이 제공한 데이터·영상은 재배포가 허용되는지 확인합니다.

## 로컬에서 미리 보기 (선택)

```bash
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000/SNU-ZERO/
```

테마: [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) (MIT)
