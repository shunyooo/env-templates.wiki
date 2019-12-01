## コンテナ側
Dockerfileに以下を追加
```Dockerfile
ENV DISPLAY=host.docker.internal:0.0
```

## ホスト側
1. XQuartzをインストール

```bash
brew cask install xquartz
open -a XQuartz
```

2. XQuartzの環境設定>セキュリティを変更
    ![image-20190725153720900](http://ww4.sinaimg.cn/large/006tNc79gy1g5c2s9hmtwj30jc0d7gnx.jpg)

