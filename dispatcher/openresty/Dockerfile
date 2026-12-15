FROM openresty/openresty:1.21.4.1-0-jammy

RUN apt-get update && \
  apt-get install -y --no-install-recommends git build-essential && \
  cd /tmp && \
  LUAROCKS_TAG="$(git ls-remote --tags --refs https://github.com/luarocks/luarocks.git 'v[0-9]*' | grep -Eo 'refs/tags/v[0-9]+(\.[0-9]+)+$' | sed 's#refs/tags/##' | sort -V | tail -n 1)" && \
  case "$LUAROCKS_TAG" in \
    v[0-9]*) ;; \
    *) echo "Could not determine the latest stable LuaRocks tag" >&2; exit 1 ;; \
  esac && \
  git clone --depth 1 --branch "$LUAROCKS_TAG" https://github.com/luarocks/luarocks.git /tmp/luarocks && \
  cd /tmp/luarocks && \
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
  rm -rf /tmp/lua-resty-http /tmp/luarocks && \
  apt-get remove -y git build-essential && \
  apt-get autoremove -y && \
  rm -rf /var/lib/apt/lists/*

COPY dispatcher/openresty/nginx.conf /usr/local/openresty/nginx/conf/nginx.conf
COPY dispatcher/openresty/conf.d/ /etc/nginx/conf.d/
COPY dispatcher/openresty/lua/ /etc/nginx/lua/

CMD ["openresty", "-g", "daemon off;"]
