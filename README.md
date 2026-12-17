# UBIVELOX 출입통제 웹 시연

리더기 브릿지 실행파일을 우선 다운로드하여 실행해주세요. (UBV_AC_WebBridge.exe)

시연 주소: https://byungku.github.io/Access-Control/

- `index.html` 출입 시연
- `issue.html` 카드 발급

내려받아 브라우저로 열어도 되며 가상 카드는 설치가 필요 없습니다.

## 바로 가기

- [출입 시연 열기](https://byungku.github.io/Access-Control/)
- [카드 발급 열기](https://byungku.github.io/Access-Control/issue.html)
- **[UBV_AC_WebBridge.exe 다운로드](https://github.com/byungku/Access-Control/raw/main/UBV_AC_WebBridge.exe)** (실제 카드를 쓸 때 필요한 Windows 프로그램)

## 출입 시연: 가상 카드

1. 사용할 카드를 고릅니다. 사원증과 방문증은 문이 열리고, 미등록 카드와 위·변조 카드는 거부됩니다.
2. **출입 인증**을 누르거나 화면의 카드를 클릭합니다. 키보드 Space도 됩니다.

페이지 안에서 인증 절차를 재현합니다. 시연용 임시 키를 열 때마다 새로 만들며, 제품의 키, 명령, 암호 규격은 들어 있지 않습니다.

## 출입 시연: 실제 카드

1. 카드 리더가 연결된 Windows PC에 [UBV_AC_WebBridge.exe](https://github.com/byungku/Access-Control/raw/main/UBV_AC_WebBridge.exe)를 내려받아 새 폴더에 넣고 실행합니다. 서명하지 않은 프로그램이라 Windows가 막으면 **추가 정보 → 실행**을 누릅니다.
2. 시연 페이지에서 **실제 카드**를 고릅니다. 브라우저가 로컬 네트워크 접근을 물으면 허용을 누릅니다.
3. 사용하는 동안 프로그램 창을 닫지 않습니다.

발급 기록은 프로그램 옆의 `data` 폴더에 저장됩니다. 다른 PC에서 발급한 카드는 그 PC의 `data` 폴더가 있어야 등록된 카드로 인식합니다.

## 카드 발급

가상 카드로 발급 5단계와 발급 이력을 재현합니다. 내용은 페이지를 닫으면 지워집니다.
실제 카드 발급은 연결 프로그램이 그 PC에서 연 페이지에서만 할 수 있고, 이 주소에서는 할 수 없습니다.
