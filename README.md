# LEE YONG JAE · Space Design Portfolio

공간디자인 포트폴리오 웹사이트입니다. 파일 하나(`index.html`)로 모든 내용이 들어 있어서 별도의 빌드 없이 GitHub Pages에 바로 올릴 수 있습니다.

## GitHub Pages로 배포하기 (git 설치 없이, 웹에서만)

1. GitHub에 로그인한 뒤 우측 상단 **+ → New repository**
   - 주소를 `내아이디.github.io` 로 만들면 사이트 주소가 `https://내아이디.github.io` 가 됩니다.
   - 다른 이름(예: `portfolio`)으로 만들면 `https://내아이디.github.io/portfolio/` 가 됩니다.
   - Public 으로 만들어 주세요. (무료 계정의 Pages는 Public 저장소가 필요합니다.)
2. 새 저장소 화면에서 **uploading an existing file** 을 눌러 이 폴더 안의 파일 3개(`index.html`, `.nojekyll`, `README.md`)를 끌어다 놓고 **Commit changes**
   - `index.html` 은 약 15MB입니다. 웹 업로드는 파일당 25MB까지라서 가능합니다.
   - 숨김 파일(`.nojekyll`)이 안 보이면 `README.md` 와 `index.html` 만 올려도 동작합니다.
3. 저장소의 **Settings → Pages** 에서
   - Source: **Deploy from a branch**
   - Branch: **main** / folder: **/(root)** → **Save**
4. 1~2분 뒤 같은 화면에 사이트 주소가 표시됩니다.

## git 명령어로 올리기

```bash
cd portfolio-site
git init
git add .
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/내아이디/저장소이름.git
git push -u origin main
```

## 내 도메인 연결하기 (선택)

1. 도메인을 구매한 업체의 DNS 설정에서 아래를 추가합니다. (값은 GitHub 공식 문서에서 한 번 더 확인하세요.)
   - 루트 도메인(`example.com`): A 레코드 `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: CNAME → `내아이디.github.io`
2. 저장소 **Settings → Pages → Custom domain** 에 도메인을 입력하고 저장합니다.
3. **Enforce HTTPS** 를 체크합니다. (적용까지 시간이 걸릴 수 있습니다.)

## 수정하고 싶을 때

- 저장소에서 `index.html` 을 새 파일로 교체해서 다시 커밋하면 사이트가 자동으로 갱신됩니다.
- 프로필 정보, 영상 주소(YouTube) 등은 `index.html` 안의 텍스트에 들어 있습니다.
