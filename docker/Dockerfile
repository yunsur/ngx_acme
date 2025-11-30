ARG DEBIAN_VERSION=12

FROM debian:${DEBIAN_VERSION} AS builder

ARG NGINX_VERSION=1.28.0
ARG NGX_ACME_VER=0.3.0
ARG TARGETPLATFORM

WORKDIR /usr/local/src/
RUN set -xe \
    && apt-get update -y \
    && apt-get --no-install-recommends --no-install-suggests -y install \
        build-essential ca-certificates git wget curl make \
        pkg-config pkgconf lsb-release \
        libpcre2-dev libpcre3-dev zlib1g-dev libssl-dev \
        libxml2-utils xsltproc \
        clang llvm libclang-dev \
        mercurial devscripts fakeroot debhelper dpkg-dev quilt \
        libparse-recdescent-perl \
    && rm -rf /var/lib/apt/lists/*

RUN set -xe \
    && curl https://sh.rustup.rs -sSf | sh -s -- -y \
    && /root/.cargo/bin/rustup default stable \
    && cp /root/.cargo/bin/cargo /usr/bin/cargo \
    && cp /root/.cargo/bin/rustc /usr/bin/rustc \
    && cp /root/.cargo/bin/rustfmt /usr/bin/rustfmt || true \
    && cargo --version \
    && rustc --version

ENV PATH="/usr/bin:${PATH}"
ENV LIBCLANG_PATH="/usr/lib/llvm-14/lib"

RUN set -xe \
    && wget http://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz \
    && tar -xzf nginx-${NGINX_VERSION}.tar.gz \
    && rm nginx-${NGINX_VERSION}.tar.gz

RUN set -xe \
    && git clone -b v${NGX_ACME_VER} https://github.com/nginx/nginx-acme.git /usr/local/src/nginx-acme

WORKDIR /usr/local/src/nginx-${NGINX_VERSION}
RUN set -xe \
    && ./configure \
        --prefix=/etc/nginx \
        --sbin-path=/usr/sbin/nginx \
        --modules-path=/usr/lib/nginx/modules \
        --conf-path=/etc/nginx/nginx.conf \
        --error-log-path=/var/log/nginx/error.log \
        --http-log-path=/var/log/nginx/access.log \
        --pid-path=/run/nginx.pid \
        --lock-path=/run/nginx.lock \
        --http-client-body-temp-path=/var/cache/nginx/client_temp \
        --http-proxy-temp-path=/var/cache/nginx/proxy_temp \
        --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp \
        --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp \
        --http-scgi-temp-path=/var/cache/nginx/scgi_temp \
        --user=nginx \
        --group=nginx \
        --with-compat \
        --with-file-aio \
        --with-threads \
        --with-http_addition_module \
        --with-http_auth_request_module \
        --with-http_dav_module \
        --with-http_flv_module \
        --with-http_gunzip_module \
        --with-http_gzip_static_module \
        --with-http_mp4_module \
        --with-http_random_index_module \
        --with-http_realip_module \
        --with-http_secure_link_module \
        --with-http_slice_module \
        --with-http_ssl_module \
        --with-http_stub_status_module \
        --with-http_sub_module \
        --with-http_v2_module \
        --with-http_v3_module \
        --with-mail \
        --with-mail_ssl_module \
        --with-stream \
        --with-stream_realip_module \
        --with-stream_ssl_module \
        --with-stream_ssl_preread_module \
        --with-cc-opt='-g -O2 -ffile-prefix-map=/home/builder/debuild/nginx-1.28.0/debian/debuild-base/nginx-1.28.0=. -fstack-protector-strong -Wformat -Werror=format-security -Wp,-D_FORTIFY_SOURCE=2 -fPIC' \
        --with-ld-opt='-Wl,-z,relro -Wl,-z,now -Wl,--as-needed -pie' \
        --add-dynamic-module=/usr/local/src/nginx-acme \
    && make modules

RUN set -xe \
    && ARCH=$(echo ${TARGETPLATFORM} | cut -d'/' -f2) \
    && cd objs \
    && tar -czf /ngx_http_acme_module_${ARCH}.so.tar.gz ngx_http_acme_module.so

FROM scratch
ARG TARGETPLATFORM
COPY --from=builder /ngx_http_acme_module_*.so.tar.gz /
