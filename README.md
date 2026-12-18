# Dear-Minami

리센느 미나미의 비공식 한국어 팬사이트입니다. Next.js App Router와 TypeScript로 만들었습니다. 서버용 데이터베이스나 환경 변수는 필요하지 않습니다.

## 내 컴퓨터에서 실행하기

Node.js 22 또는 24와 npm이 설치된 환경에서 `package.json`이 있는 폴더를 엽니다.

```sh
npm ci
npm run dev
```

브라우저에서 [localhost:3000](http://localhost:3000)을 엽니다. 배포 전에는 개발 서버를 종료하고 아래 명령을 실행합니다.

```sh
npm run build
npm run start
```

## Vercel 배포하기

1. 압축을 푼 뒤 `package.json`, `package-lock.json`, `app/`, `public/`이 있는 프로젝트를 GitHub 저장소에 올립니다.
2. [Vercel 새 프로젝트](https://vercel.com/new)에서 해당 저장소를 가져옵니다.
3. Root Directory를 `package.json`이 있는 폴더로 설정합니다. 저장소 최상단에 파일들이 있다면 기본값을 유지합니다.
4. Framework Preset이 **Next.js**인지 확인합니다. 빌드 명령과 출력 폴더는 기본값을 사용합니다.
5. 사진과 썸네일의 공개 사용 가능 여부를 확인한 후 Deploy를 선택합니다.

GitHub를 거치지 않고 직접 배포하려면 프로젝트 폴더에서 `npx vercel`로 미리보기를 만든 뒤 `npx vercel --prod`로 배포할 수도 있습니다. [Next.js 배포 문서](https://vercel.com/docs/frameworks/full-stack/nextjs)를 참고하세요.

## 사진과 영상 찾기

사진 1,000장을 한 페이지에 12장씩, YouTube 영상 150개를 8개씩 표시합니다. 갤러리의 활동 시기 선택과 테마, 검색어는 함께 적용됩니다. 하트 버튼으로 저장한 사진을 따로 볼 수 있습니다. 확대 화면에서는 좌우 방향키 또는 휴대폰 스와이프로 현재 검색 결과 안에서 이동합니다.

- **활동 시기**는 Re:Scene, SCENEDROME, Glow Up, Dearest, lip bomb, Runaway, Pretty Girl, With 순입니다. 현장 보도 사진은 기사나 사진 게시일과 해당 시기의 활동을 기준으로 나눴습니다. 팬 사진은 게시물의 설명과 콘셉트를 참고했습니다. 정확한 촬영일이 아닐 수 있습니다. 시기가 불확실한 자료는 ‘시기 미확인’에 모았습니다.
- **미나미 갸루**는 거제와 갸루 콘셉트 관련 사진과 영상입니다. **With You**는 ‘With’ 활동과 ‘Still With You’ 커버를 함께 찾기 위한 테마입니다. **하프물범**은 팬들이 해당 별명으로 소개한 자료와 초반 활동 중 이 테마에 어울리는 사진을 모은 편집 분류입니다.
- 영상은 직캠 79개, 쇼츠 38개, 라이브·커버 12개, 예능·기타 21개입니다. 썸네일을 누르면 해당 YouTube 페이지가 열립니다. 영상 파일은 포함하지 않습니다.
- 브라우저에는 가벼운 WebP 미리보기가 먼저 표시됩니다. 확대할 때 일부 사진은 네이버 이미지의 큰 미리보기를 요청하며 실패하면 로컬 사진을 표시합니다. 사진 출처는 확대 화면 아래에 있습니다. 외부 원문이나 영상은 게시자 설정에 따라 변경될 수 있습니다.

## 관리 방법

- 기존 대표 사진 8장과 첫 직캠 4개는 `app/archive.ts`와 `public/photos/`에서 관리합니다. 사진 순서를 바꾸면 `slides`와 `app/page.tsx`의 프로필 사진 인덱스도 확인하세요.
- 추가한 992장과 146개는 `app/records.json`의 `photos`, `videos` 배열에 있습니다. 해당 사진과 썸네일은 `public/archive/{id}.webp`에 저장합니다. 각 영상의 id는 YouTube 영상 ID입니다.
- 새 사진을 넣으려면 고유한 id, 활동명 album, 테마 배열 tags, 게시일 date, 원문 URL source, 확대 URL zoom, 분류 type을 지정합니다. 날짜와 확대 URL이 없다면 빈 문자열을 사용합니다. 시기가 불분명하면 album은 ‘팬 모음’으로 둡니다. 테마와 검색어는 `app/archive.ts`에서 관리합니다.
- 메인 화면과 프로필은 `app/page.tsx`, 색상과 반응형 화면은 `app/style.css`, 아이콘과 공식 채널은 `app/art.tsx`에서 수정합니다.
- 하트는 현재 브라우저의 로컬 저장소에 저장됩니다. 파일 미리보기와 배포 사이트, 기기별로 따로 관리됩니다.
- 프로젝트 외부의 HTML 미리보기는 제작 시점의 사본입니다. 배포할 때는 프로젝트 폴더만 사용하세요.

## 자료 출처

- [미나미 프로필](https://kprofiles.com/minami-rescene-profile/)
- 리센느 공식 X의 [Runaway](https://x.com/RESCENEofficial/status/2039659608197698016), [lip bomb](https://x.com/RESCENEofficial/status/1985301029316083795), [Re:Scene](https://x.com/RESCENEofficial/status/1769743059259097461) 콘셉트 사진과 [RESCENE GLOBAL의 Glow Up 게시물](https://x.com/RESCENEGLOBAL/status/1883140525035000218)
- 추가 자료의 게시물 링크와 YouTube ID는 `app/records.json`에 기록했습니다. 언론 보도, 팬 커뮤니티와 블로그의 사진에는 단체 사진과 방송 캡처도 포함됩니다. [미나미 사진집](https://gall.dcinside.com/mgallery/board/view/?id=rescene1&no=163846), [하프물범 시절](https://gall.dcinside.com/mgallery/board/view/?id=reminami&no=419), [갸루 미나미 in 거제](https://gall.dcinside.com/mgallery/board/view/?id=reminami&no=283), [Still With You](https://www.youtube.com/watch?v=DWfTD9f3Z2A) 등에서 확인할 수 있습니다.
- 기존 직캠은 [LOVE ATTACK](https://www.youtube.com/watch?v=J1jieqZD7O4), [Glow Up](https://www.youtube.com/watch?v=hfkWaCt7M6c), [Deja Vu](https://www.youtube.com/watch?v=5iDe16H5rO0), [파주 K-컬처 페스티벌](https://www.youtube.com/watch?v=JLDr6O-BJS0)입니다.
- [구름 사진](https://unsplash.com/photos/fluffy-clouds-float-in-a-light-blue-sky-q1Vb0sT56Ps)은 Miguel Ángel Padriñán Alba의 Unsplash 사진입니다.
- 글꼴은 Fontsource의 Cormorant Garamond, Parisienne, Caveat, DM Sans를 사용합니다.

사진과 썸네일의 권리는 각 권리자에게 있습니다. 공개 재사용 허락을 별도로 받지 않았습니다. 공개 전 사용 조건을 확인하고 필요한 경우 허락받은 이미지로 교체하세요.
