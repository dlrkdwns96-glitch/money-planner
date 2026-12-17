# 2027 계약직 1년 플랜

`index.html` 하나로 동작하는 개인용 1년 계획 웹앱입니다.

## GitHub Pages에서 열기

1. 새 저장소를 만들고 이 폴더의 `index.html`을 저장소 루트에 올립니다.
2. GitHub 저장소의 **Settings → Pages**로 갑니다.
3. **Build and deployment → Source**에서 **Deploy from a branch**를 고릅니다.
4. Branch를 `main`, 폴더를 `/(root)`로 저장합니다.
5. 잠시 뒤 `https://<아이디>.github.io/<저장소이름>/` 주소로 열립니다.

## 저장에 대해

- 입력한 숫자와 체크리스트는 브라우저의 `localStorage`에 저장됩니다.
- 같은 브라우저라면 다시 열어도 값이 남아 있고, 다른 기기·브라우저와는 자동으로 동기화되지 않습니다.
- `숫자 조정`에서 급여·생활비·저축액·주거비 상한을 바꾸면 모든 화면이 바로 다시 계산됩니다.
