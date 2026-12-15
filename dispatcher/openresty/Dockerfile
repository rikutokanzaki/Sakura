FROM openresty/openresty:1.21.4.1-0-jammy

RUN apt-get update && \
  apt-get install -y --no-install-recommends git curl build-essential && \
  cd /tmp && \
  curl -fsSL https://api.github.com/repos/luarocks/luarocks/releases/latest -o luarocks-release.json && \
  LUAROCKS_VERSION="$(sed -n 's/.*"tag_name": "v\([^"]*\)".*/\1/p' luarocks-release.json)" && \
  case "$LUAROCKS_VERSION" in \
    ''|*[!0-9.]*) echo "Could not determine the latest LuaRocks release" >&2; exit 1 ;; \
  esac && \
  curl -fSL "https://luarocks.github.io/luarocks/releases/luarocks-${LUAROCKS_VERSION}.tar.gz" -o "luarocks-${LUAROCKS_VERSION}.tar.gz" && \
  tar xzf "luarocks-${LUAROCKS_VERSION}.tar.gz" && \
  cd "luarocks-${LUAROCKS_VERSION}" && \
  ./configure \
    --prefix=/usr/local/openresty/luajit \
    --with-lua=/usr/local/openresty/luajit \
    --with-lua-include=/usr/local/openresty/luajit/include/luajit-2.1 && \
  make build && \
  make install && \
  cd /tmp && \
  git clone https://github.com/ledgetech/lua-resty-http.git && \
  cd lua-resty-http && \
  /usr/local/openresty/luajit/bin/luarocks make && \
  cd / && \
  rm -rf /tmp/lua-resty-http "/tmp/luarocks-${LUAROCKS_VERSION}" "/tmp/luarocks-${LUAROCKS_VERSION}.tar.gz" /tmp/luarocks-release.json && \
  apt-get remove -y git curl build-essential && \
  apt-get autoremove -y && \
  rm -rf /var/lib/apt/lists/*

COPY dispatcher/openresty/nginx.conf /usr/local/openresty/nginx/conf/nginx.conf
COPY dispatcher/openresty/conf.d/ /etc/nginx/conf.d/
COPY dispatcher/openresty/lua/ /etc/nginx/lua/

CMD ["openresty", "-g", "daemon off;"]
