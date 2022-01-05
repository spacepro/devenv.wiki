* iTerm2 설치
  - https://iterm2.com/downloads.html
* Source code pro 폰트 패밀리 설치
  - https://fonts.google.com/specimen/Source+Code+Pro
  - 다운로드 후 압축풀고 *.ttf 클릭하여 열기 -> 서체관리자 -> 서체설치 클릭
* Hack Nerd 폰트 설치
  - https://www.nerdfonts.com
  - Hack Nerd 폰트 찾아서 다운로드
* Powerline 폰트 설치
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
```
* Xcode Command line 설치
```bash
xcode-select --install
```
* Home brew 설치
  - https://brew.sh/index_ko 참고하여 터미널에서 아래 명령 실행
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 설치 완료 후 화면의 Next steps: 지시에 따라 아래 명령 수행
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/user/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```
* zsh & wget 설치
```bash
brew install zsh
brew install wget
```
* oh my zsh 설치 & 업데이트
  - https://github.com/ohmyzsh/ohmyzsh 참고하여 아래 명령 실행
```bash
sh -c "$(wget -O- https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
omz update
```
* iTerm2 터미널에서 이미지 보기
  - https://www.iterm2.com/documentation-images.html