# my_aerospace_setting

macOS 타일링 윈도우 매니저 [AeroSpace](https://github.com/nikitabobko/AeroSpace)의 개인 설정입니다.
vim 방향키 기반 포커스 이동, 워크스페이스별 앱 자동 할당, 리사이즈/서비스 모드를 미리 잡아뒀습니다.

저장소에 들어 있는 건 `aerospace.toml` 하나뿐입니다. 실제 창 관리는 AeroSpace 본체가 하므로 아래 순서대로 설치하세요.

## 설치

```bash
# Homebrew가 없다면 먼저 설치
command -v brew >/dev/null || /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# AeroSpace 설치
brew install --cask nikitabobko/tap/aerospace

# 설정 디렉터리 준비, 기존 설정이 있으면 백업
mkdir -p ~/.config/aerospace
[ -f ~/.config/aerospace/aerospace.toml ] && mv ~/.config/aerospace/aerospace.toml ~/.config/aerospace/aerospace.toml.bak

# 설정 내려받기
curl -fsSL https://raw.githubusercontent.com/hunhee99/my_aerospace_setting/main/aerospace.toml \
  -o ~/.config/aerospace/aerospace.toml

# 실행 및 적용
open -a AeroSpace
aerospace reload-config
```

처음 실행하면 macOS가 손쉬운 사용 권한을 요청합니다. `시스템 설정 > 개인정보 보호 및 보안 > 손쉬운 사용`에서 AeroSpace를 허용해야 창이 제어됩니다.

로그인 시 자동 실행이 켜져 있습니다(`start-at-login = true`). 원치 않으면 `aerospace.toml`에서 `false`로 바꾸면 됩니다.

## 단축키

표기는 macOS 키 기준입니다. `⌥` Option, `⇧` Shift, `⌘` Command, `↩` Return, `⇥` Tab, `⌫` Delete.
설정 파일 안에서는 각각 `alt`, `shift`, `cmd`, `enter`, `tab`, `backspace`로 적혀 있습니다.

### 포커스와 창 이동

| 키 | 동작 |
|---|---|
| `⌥` + `H` `J` `K` `L` | 왼쪽 / 아래 / 위 / 오른쪽 창으로 포커스 이동 |
| `⌥⇧` + `H` `J` `K` `L` | 창을 해당 방향으로 이동 |
| `⌥⌘` + `H` `L` | 왼쪽 / 오른쪽 모니터로 포커스 이동 |

### 레이아웃과 크기

| 키 | 동작 |
|---|---|
| `⌥` + `/` | 타일 가로/세로 전환 |
| `⌥` + `,` | 아코디언 가로/세로 전환 |
| `⌥` + `F` | 전체화면 전환 |
| `⌥⇧` + `Space` | 플로팅 / 타일링 전환 |
| `⌥` + `-` / `=` | 창 크기 축소 / 확대 |
| `⌥⇧` + `;` / `,` | 오른쪽 / 왼쪽 창과 합치기 |

### 워크스페이스

| 키 | 동작 |
|---|---|
| `⌥` + `1` ~ `0` | 워크스페이스 1~10으로 전환 |
| `⌥⇧` + `1` ~ `0` | 현재 창을 해당 워크스페이스로 보내기 (포커스는 유지) |
| `⌥` + `⇥` | 직전 워크스페이스로 전환 |
| `⌥⇧` + `⇥` | 현재 워크스페이스를 다른 모니터로 이동 (멀티 모니터) |

### 모드

| 키 | 동작 |
|---|---|
| `⌥` + `R` | 리사이즈 모드 진입. `H` `J` `K` `L`로 크기 조절, `esc` 또는 `↩`로 종료 |
| `⌥⇧` + `↩` | 서비스 모드 진입 |

서비스 모드 안에서는 이렇게 동작합니다.

| 키 | 동작 |
|---|---|
| `esc` | 설정 리로드 후 종료 |
| `R` | 워크스페이스 트리 평탄화 |
| `F` | 플로팅 전환 |
| `⌫` | 현재 창을 제외한 나머지 닫기 |
| `H` `J` `K` `L` | 해당 방향 창과 합치기 |

## 앱 자동 할당

| 워크스페이스 | 앱 |
|---|---|
| 1 | VS Code |
| 2 | Safari, Chrome |
| 3 | Terminal, iTerm2, Warp |
| 4 | Slack, Discord |
| 플로팅 | 시스템 설정, Finder, 계산기 |

다른 앱을 쓴다면 `aerospace.toml` 아래쪽 `[[on-window-detected]]` 섹션의 `app-id`를 바꾸세요.
bundle ID는 아래 명령으로 확인합니다.

```bash
osascript -e 'id of app "앱이름"'
```

## 업데이트

```bash
curl -fsSL https://raw.githubusercontent.com/hunhee99/my_aerospace_setting/main/aerospace.toml \
  -o ~/.config/aerospace/aerospace.toml && aerospace reload-config
```

## 되돌리기

```bash
# 백업해둔 설정 복원
mv ~/.config/aerospace/aerospace.toml.bak ~/.config/aerospace/aerospace.toml 2>/dev/null

# 앱 제거
brew uninstall --cask aerospace
```

## 라이선스

설정 파일은 자유롭게 쓰고 고치셔도 됩니다. AeroSpace 본체는 [MIT 라이선스](https://github.com/nikitabobko/AeroSpace/blob/main/LICENSE)를 따릅니다.
