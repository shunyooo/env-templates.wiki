### Nvidia Docker が対応しているか

https://github.com/NVIDIA/nvidia-docker

```bash
docker run --gpus all nvidia/cuda:9.0-base nvidia-smi
```

### docker-compose 対応

http://tech.wonderpla.net/entry/2017/12/19/110000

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