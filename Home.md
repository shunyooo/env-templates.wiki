# メモ

バッジイメージリンク
```
https://img.shields.io/docker/cloud/build/syunyooo/{docker-hub-repo-name}.svg?logo=docker&logoColor=white&style=for-the-badge
```

gsutil install
```bash
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] http://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list \
    && curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add - \
    && sudo apt-get update && sudo apt-get -y install google-cloud-sdk \
    && apt-get clean && rm -rf /var/lib/apt/lists/*
```