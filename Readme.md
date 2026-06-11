1. 将Makefile中的SLIM设置为true,是为了不执行Dockerfile中下面的cp命令：因为当前使用的容器没有路径/mnt/plugins-bundled
ARG SLIM=true
RUN --mount=type=bind,from=go-src,source=/tmp/grafana/data/plugins-bundled,target=/mnt/plugins-bundled \
  if [ "$SLIM" != "true" ]; then \
    cp -a /mnt/plugins-bundled/. ./data/plugins-bundled/; \
  fi

2. 将docker buildx build命令改为docker build， 是因为使用docker buildx build命令时在执行下面的代码时会报找不到/xxx/.../tempo... 这个路径：
RUN cd /go/pkg/mod/github.com/grafana/tempo@v1.5.1-0.20251027222923-cbe5f845dc7b && \
    patch -p1 < /tmp/grafana/CVE-2026-21728.patch && \
    patch -p1 < /tmp/grafana/CVE-2026-28377.patch && \
    cd /tmp/grafana

3.在构建镜像时对其中的漏洞进行了修复，具体修复的漏洞：
CVE-2026-21728.patch 
CVE-2026-28377.patch
CVE-2026-42151 （prometheus-CVE/）
虽然添加了漏洞修复补丁，但是trivy工具仍然能扫描出来，因为trivy在扫描漏洞时会根据项目的版本进行扫描，有时并不会实际扫描修复的代码
