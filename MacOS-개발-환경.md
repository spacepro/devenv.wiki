### 필수 툴 설치
* Xcode Command line 설치
```bash
xcode-select --install
```
* Homebrew 설치
  - https://brew.sh/ko 참고하여 터미널에서 아래 명령 실행
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 설치 완료 후 화면의 Next steps: 지시에 따라 아래 명령 수행
  echo >> /Users/user/.zprofile
  echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/user/.zprofile
  eval "$(/opt/homebrew/bin/brew shellenv)"
```
* coreutils 설치
```
brew install coreutils
```
* wget 설치
```
brew install wget
```
* pkg-config 설치
```
brew install pkg-config
```
* iTerm2 설치
  - https://iterm2.com/downloads.html
* 커스텀 컬러스킴 적용
  - 아래 내용을 로컬 파일로 저장 (파일명: Custom.itermcolors)
    - https://raw.githubusercontent.com/spacepro/devenv/master/mac/iTerm2/Custom.itermcolors
  - iTerm2 > Preferences > Profile > Colors > Color Presets > Import 선택 후 열기
* iTerm2 터미널에서 이미지 보기
  - https://www.iterm2.com/documentation-images.html
### 필수 폰트 설치
* Source code pro 패밀리 설치
  - https://fonts.google.com/specimen/Source+Code+Pro
  - 다운로드 후 압축풀고 *.ttf 클릭하여 열기 -> 서체관리자 -> 서체설치 클릭
* Hack Nerd 설치
  - https://www.nerdfonts.com
  - Hack Nerd 폰트 찾아서 다운로드
```bash
brew install font-hack-nerd-font
```
* Powerline 설치
  - https://github.com/powerline/fonts
```bash
# clone
git clone https://github.com/powerline/fonts.git --depth=1
# install
cd fonts
./install.sh
# clean-up a bit
cd ..
rm -rf fonts

# Powerline Extra Symbols 다운로드 & 설치
wget https://github.com/ryanoasis/powerline-extra-symbols/blob/master/PowerlineExtraSymbols.otf
# Finder에서 클릭 -> 서체관리자 -> 설치
```
* iTerm2 폰트 설정하기
![iterm2_font](https://github.com/spacepro/devenv/raw/master/resource/wiki/iterm2_fonts.png)
### Zshell 설치
* zsh 설치
```bash
brew install zsh
```
* oh-my-zsh 설치 & 업데이트
  - https://github.com/ohmyzsh/ohmyzsh 참고하여 아래 명령 실행
```bash
sh -c "$(wget -O- https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
omz update
```
* antigen 설치 (plugin manager)
  - https://github.com/zsh-users/antigen
```bash
brew install antigen
# install path: /opt/homebrew/share/antigen/antigen.zsh
```
* powerline 커스텀 테마 설치
  - 하단 사이트 **Option 4: Install for antigen** 참고
  - https://github.com/Powerlevel9k/powerlevel9k/wiki/Install-Instructions#option-4-install-for-antigen
### .zshrc 결과
```bash

export ZSH="$HOME/.oh-my-zsh"
export TERM="xterm-256color"

# plugins
source /opt/homebrew/share/antigen/antigen.zsh
antigen use oh-my-zsh
antigen bundle git
antigen bundle heroku
antigen bundle pip
antigen bundle lein
antigen bundle command-not-found
antigen bundle zsh-users/zsh-syntax-highlighting
antigen bundle zsh-users/zsh-autosuggestions
antigen bundle djui/alias-tips

# powerlevel9
POWERLEVEL9K_INSTALLATION_PATH=$ANTIGEN_BUNDLES/bhilburn/powerlevel9k
antigen theme bhilburn/powerlevel9k powerlevel9k
antigen apply

# custom theme
POWERLEVEL9K_DISABLE_PROMPT=true
POWERLEVEL9K_DISABLE_RPROMPT=true
POWERLEVEL9K_MODE='awesome-fontconfig'
POWERLEVEL9K_LEFT_PROMPT_ELEMENTS=(context dir rbenv vcs status)
ZSH_THEME="powerlevel9k/powerlevel9k"
```
### ssh config 생성
  - mkdir ~/.ssh && vi ~/.ssh/config 아래 내용으로 저장
  - 이후 아래 커멘드로 쉽게 접속 가능하며 yubikey 하루 한번만 인증하면 됨
    - $ ssh ncon 
```
Host vm
  HostName centos.vm
  User xxxxx
  ControlMaster auto
  ControlPath ~/.ssh/%r@%h-%p
  ControlPersist 24h
Host ncon
  HostName ncon1.xxxsystem.com
  User xxxxx
  ControlMaster auto
  ControlPath ~/.ssh/%r@%h-%p
  ControlPersist 24h
Host dgw
  HostName dgw01.xxxsystem.com
  User xxxxx
  ControlMaster auto
  ControlPath ~/.ssh/%r@%h-%p
  ControlPersist 24h
```
### 유용한 툴 설치
* scm breeze 설치 (easy git commands)
  - https://github.com/scmbreeze/scm_breeze
  - 설치 완료 후 alias사용시(예, ll) 오류 조치법
  - /Users/user/.scm_breeze/lib/git/shell_shortcuts.sh 열고 아래와 같이 두줄 수정
```
    - 119:    ll_command=(\gls --group-directories-first) # ls -> gls 수정
    - 122:    ll_command=(\gls) # ls -> gls 수정
```
* Awesome vim 설치
  - https://github.com/amix/vimrc
  - https://vimawesome.com
```
git clone --depth=1 https://github.com/amix/vimrc.git ~/.vim_runtime
sh ~/.vim_runtime/install_awesome_vimrc.sh
```
* nginx 빌드 & 설치
  - 로컬에 아래 스크립트 다운로드 후 실행
  - https://raw.githubusercontent.com/spacepro/devenv/master/mac/nginx/nginx-onestop-install-for-m1-mac.sh
* JDK 설치
  - LTS버전중 tar.gz을 받아 원하는 위치에 압축 해제
  - https://adoptium.net/releases.html?variant=openjdk8
* NVM (Node Version Manager) 설치
  - https://github.com/nvm-sh/nvm
### Rancher Desktop 설치 (Docker Desktop 대안)
* 아래 사이트에서 ```Rancher.Desktop-0.7.1.aarch64.dmg``` 파일 다운로드
  - https://rancherdesktop.io
* rancher desktop 앱 실행전 아래 명령 수행
```
sudo mkdir /usr/local/bin
sudo chown -R $(whoami) /usr/local/bin
```
* 앱이 실행되면 좌측 Supporting Utilities탭 선택 후 심볼릭 링크 생성 체크