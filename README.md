# Pixel Pow Privacy Policy

App Store 제출용 개인정보 처리방침 정적 페이지 리포지토리입니다.

## 파일 구조

- `index.html`: 개인정보 처리방침 페이지

## 이름/이메일 수정

`index.html` 하단 `CONTACT` 객체만 수정하면 한글/영문 섹션에 동시에 반영됩니다.

```html
const CONTACT = {
    developerNameKo: "[이름]",
    developerNameEn: "[Name]",
    email: "[이메일 주소]"
};
```

## 로컬 확인

```bash
open /Users/heo1408/Documents/New\ project/pixel-pow-privacy-policy/index.html
```

## GitHub Pages 배포(권장)

1. GitHub에 새 리포 생성 (예: `pixel-pow-privacy-policy`)
2. 아래 명령 실행

```bash
cd /Users/heo1408/Documents/New\ project/pixel-pow-privacy-policy
git remote add origin <YOUR_GITHUB_REPO_URL>
git branch -M main
git push -u origin main
```

3. GitHub 리포 `Settings > Pages`에서:
- Source: `Deploy from a branch`
- Branch: `main` / `/ (root)`

배포 URL 예시:
`https://<github-username>.github.io/pixel-pow-privacy-policy/`
