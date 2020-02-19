# nvidia-docker 対応

> https://github.com/NVIDIA/nvidia-docker

単純なdocker runでは runtime を指定すればいける

```bash
docker run --gpus all nvidia/cuda:9.0-base nvidia-smi
```

# docker-compose 対応


http://tech.wonderpla.net/entry/2017/12/19/110000

docker-compose 3系ではruntimeの指定ができないので、default runtimeを指定して対応しなければならない。

### runtimeの変更
```bash
sudo tee /etc/docker/daemon.json <<EOF
{
    "default-runtime": "nvidia", 
    "runtimes": {
        "nvidia": {
            "path": "/usr/bin/nvidia-container-runtime",
            "runtimeArgs": []
        }
    }
}
EOF
sudo systemctl restart docker
```

### docker-compose チェック
```bash
tee docker-compose.yml <<EOF
version: '3'
services:
  nvidia:
    image: nvidia/cuda
    command: nvidia-smi
EOF
docker-compose up
```

