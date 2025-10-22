# Higress 插件开发指南

docker push 默认不是 OCI artifact，Istio/Higress 拉不到 manifest → MANIFEST_UNKNOWN。
用 wasm-to-oci push 或 docker buildx --output oci-mediatypes=true 重新打包推送即可解决。

## 1. 准备目录

```bash
.
├── higress-bs-plugin.wasm
└── Dockerfile
```

## 2. Dockerfile 内容（空镜像，只放 wasm）

```bash
FROM scratch
COPY higress-bs-plugin.wasm /
```

## 3. 构建时把 media-type 设成 OCI artifact

```bash
docker buildx build --platform=linux/amd64 \
 -t 192.168.110.86:5000/higress-bs-plugin:1.0.0 \
 --output type=image,oci-mediatypes=true,push=true .
```

## 镜像打包

```bash
docker buildx build --platform=linux/amd64 \
     -t 192.168.110.86:5000/higress-bs-plugin:1.0.0 \
     --output type=image,oci-mediatypes=true,push=true .
```

## 开发须知

1. 插件镜像必须为 OCI 镜像
2. 插件镜像拉取失败会导致 higress-gateway Pod 报错启动失败
3. 插件镜像必须基于 scratch 镜像来构建
4. 插件镜像根目录必须有 /plugin.wasm 文件
