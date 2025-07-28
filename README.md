# nikochan-android

[Bubblewrap CLI](https://github.com/GoogleChromeLabs/bubblewrap/blob/main/packages/cli/README.md) をインストール
```sh
npm i -g @bubblewrap/cli@latest
```

baseブランチでバージョンを更新してプロジェクトを再作成する。
app/src/main/res/xml/shortcuts.xml はbuild時になぜか変更されるのでどっちでもいい
```sh
git switch base
bubblewrap update --appVersionName=25.xx.yy
pngquant --ext .png --speed 1 `fd .png` --force
git add -A
git commit -m "ver.x"
git push
```

それをmainブランチにマージしてmainでビルドする。
プロジェクトに変更を加える場合はmainブランチで行う。
絶対にmainをbaseにマージしてはいけない。
```sh
git switch main
git merge base
bubblewrap build
```

mainブランチでは
https://bandarra.me/posts/Integrating-in-app-reviews-with-Trusted-Web-Activity
https://github.com/pwa-builder/PWABuilder/issues/4896
に従ってin-app-reviewを実装してある

minSdkVersionを21から24(Android7)に上げている。
Android6以下はChromeが111より古いのでおそらくNikochanは動かない
minSdkVersionを26(Android8)まで上げるとさらに1割サイズを削減できるが、
28(Android9)まで上げるとなぜか逆に増える...
