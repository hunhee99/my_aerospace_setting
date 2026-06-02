# 🪟 My AeroSpace Config

[AeroSpace](https://github.com/nikitabobko/AeroSpace) (macOS i3 스타일 타일링 윈도우 매니저)용 개인 설정입니다.
vim 스타일 포커스 이동, 워크스페이스 자동 할당, 서비스/리사이즈 모드 등이 미리 구성되어 있습니다.

> ⚠️ macOS 전용입니다. AeroSpace 본체가 실제 창 관리를 담당하므로, 이 설정만으로는 동작하지 않고 **AeroSpace 설치가 필요**합니다. 아래 명령이 설치까지 한 번에 처리합니다.

---

## 🚀 설치 (복붙 한 번)

```bash
# 1) Homebrew 없으면 먼저 설치
command -v brew >/dev/null || /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2) AeroSpace 설치
brew install --cask nikitabobko/tap/aerospace

# 3) 설정 디렉터리 준비 + 기존 설정 백업
mkdir -p ~/.config/aerospace
[ -f ~/.config/aerospace/aerospace.toml ] && mv ~/.config/aerospace/aerospace.toml ~/.config/aerospace/aerospace.toml.bak

# 4) 이 설정 내려받기
curl -fsSL https://raw.githubusercontent.com/hunhee99/my_aerospace_setting/main/aerospace.toml \
  -o ~/.config/aerospace/aerospace.toml

# 5) AeroSpace 실행 + 설정 적용
open -a AeroSpace
aerospace reload-config
```

### 최초 실행 시
- macOS가 **손쉬운 사용(Accessibility) 권한**을 요청합니다 → `시스템 설정 → 개인정보 보호 및 보안 → 손쉬운 사용`에서 AeroSpace 허용.
- 로그인 시 자동 시작이 켜져 있습니다(`start-at-login = true`). 끄려면 `aerospace.toml`에서 `false`로 변경.

### 업데이트
```bash
curl -fsSL https://raw.githubusercontent.com/hunhee99/my_aerospace_setting/main/aerospace.toml \
  -o ~/.config/aerospace/aerospace.toml && aerospace reload-config
```

### 제거 / 원복
```bash
# 설정 원복
mv ~/.config/aerospace/aerospace.toml.bak ~/.config/aerospace/aerospace.toml 2>/dev/null
# 앱 제거
brew uninstall --cask aerospace
```

---

## ⌨️ 단축키 (`alt` = Option 키)

### 포커스 / 창 이동 (vim 스타일)
| 키 | 동작 |
|----|------|
| `alt + h/j/k/l` | 왼/아래/위/오른쪽 창으로 포커스 |
| `alt + shift + h/j/k/l` | 창을 해당 방향으로 이동 |
| `alt + cmd + h/l` | 왼/오른쪽 모니터로 포커스 이동 |

### 레이아웃 / 크기
| 키 | 동작 |
|----|------|
| `alt + /` | 타일 ↔ 가로/세로 토글 |
| `alt + ,` | 아코디언 ↔ 가로/세로 토글 |
| `alt + f` | 풀스크린 토글 |
| `alt + shift + space` | 플로팅 ↔ 타일링 토글 |
| `alt + - / =` | 창 크기 축소 / 확대 |
| `alt + shift + ;` / `alt + shift + ,` | 인접 창을 오른쪽 / 왼쪽으로 묶기(join) |

### 워크스페이스
| 키 | 동작 |
|----|------|
| `alt + 1~0` | 워크스페이스 1~10 전환 |
| `alt + shift + 1~0` | 현재 창을 해당 워크스페이스로 이동(포커스 유지) |
| `alt + tab` | 직전 워크스페이스로 전환 |
| `alt + shift + tab` | 현재 워크스페이스를 다른 모니터로 이동(멀티 모니터 전용) |

### 모드
| 키 | 동작 |
|----|------|
| `alt + r` | **리사이즈 모드** 진입 (`h/j/k/l`로 크기 조절, `esc`/`enter` 종료) |
| `alt + shift + enter` | **서비스 모드** 진입 |

#### 서비스 모드 키
| 키 | 동작 |
|----|------|
| `esc` | 설정 리로드 후 종료 |
| `r` | 워크스페이스 트리 평탄화 |
| `f` | 플로팅 토글 |
| `backspace` | 현재 창 외 모두 닫기 |
| `h/j/k/l` | 인접 창 방향별 묶기(join) |

---

## 🗂 앱 자동 할당
| 워크스페이스 | 앱 |
|------|-----|
| 1 | VS Code |
| 2 | Safari, Chrome |
| 3 | Terminal, iTerm2, Warp |
| 4 | Slack, Discord |
| 플로팅 | 시스템 설정, Finder, 계산기 |

> 다른 앱을 쓰면 `aerospace.toml` 하단 `[[on-window-detected]]` 섹션의 `app-id`를 바꾸세요.
> 앱의 bundle ID는 `osascript -e 'id of app "앱이름"'`로 확인할 수 있습니다.

---

## 📄 라이선스
설정 파일은 자유롭게 사용/수정하세요. AeroSpace 본체는 [MIT 라이선스](https://github.com/nikitabobko/AeroSpace/blob/main/LICENSE)를 따릅니다.
