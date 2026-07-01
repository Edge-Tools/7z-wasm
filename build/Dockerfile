FROM emscripten/emsdk:5.0.7 AS builder

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      make xz-utils ca-certificates curl \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

ARG VERSION=26.01
ARG SOURCE_SHA256=b2389e0e930b2f9a348cf0fe7d9870a46482a8ec044ee0bdf42e2136db31c3d6
ENV VERSION=${VERSION}

WORKDIR /src

RUN VSLUG=$(echo "${VERSION}" | tr -d .) \
    && curl -fsSL "https://github.com/ip7z/7zip/releases/download/${VERSION}/7z${VSLUG}-src.tar.xz" -o 7z-src.tar.xz \
    && echo "${SOURCE_SHA256}  7z-src.tar.xz" | sha256sum -c - \
    && tar -xJf 7z-src.tar.xz && rm 7z-src.tar.xz \
    && test -d CPP/7zip/Bundles/Alone2

RUN printf '%s\n' \
      '#define _GNU_SOURCE 1' \
      '#include <errno.h>' \
      '#include <string.h>' \
      '#include <sched.h>' \
      '#include <sys/sysinfo.h>' \
      'int sched_getaffinity(pid_t pid, size_t sz, cpu_set_t *mask) {' \
      '  (void)pid; (void)sz; (void)mask;' \
      '  errno = ENOSYS;' \
      '  return -1;' \
      '}' \
      'int sysinfo(struct sysinfo *info) {' \
      '  if (info) memset(info, 0, sizeof(*info));' \
      '  return 0;' \
      '}' \
      > /tmp/wasm-stubs.c \
    && emcc -O2 -pthread -c /tmp/wasm-stubs.c -o /tmp/wasm-stubs.o

WORKDIR /src/CPP/7zip/Bundles/Alone2

COPY js /src/js

ENV CFLAGS="-O2 -msimd128 -pthread"
ENV CXXFLAGS="-O2 -msimd128 -pthread"
ENV SEVENZ_LDFLAGS="\
    /tmp/wasm-stubs.o \
    -O2 \
    -pthread \
    -sPROXY_TO_PTHREAD \
    -sPTHREAD_POOL_SIZE=4 \
    --post-js /src/js/post.js \
    -sWASM_BIGINT=1 \
    -sALLOW_MEMORY_GROWTH=1 \
    -sINITIAL_MEMORY=134217728 \
    -sMAXIMUM_MEMORY=2147483648 \
    -sSTACK_SIZE=5242880 \
    -sEXIT_RUNTIME=1 \
    -sFORCE_FILESYSTEM=1 \
    -sERROR_ON_UNDEFINED_SYMBOLS=0 \
    -sEXPORTED_RUNTIME_METHODS=callMain,FS,NODEFS,WORKERFS,ENV \
    -sINCOMING_MODULE_JS_API=arguments,noInitialRun,wasmBinary,locateFile,preRun,postRun,instantiateWasm,print,printErr,onExit,onAbort,mainScriptUrlOrBlob \
    -sMODULARIZE=1 \
    -sEXPORT_ES6=1 \
    -lnodefs.js -lworkerfs.js \
"

RUN emmake make -f makefile.gcc \
      CXX=em++ \
      CC=emcc \
      LIB2= \
      LFLAGS_NOEXECSTACK= \
      SHARED_EXT=.mjs \
      CFLAGS_BASE2="-pthread -msimd128" \
      CXXFLAGS_BASE2="-pthread -msimd128" \
      LDFLAGS="$SEVENZ_LDFLAGS" \
      -j$(nproc)

RUN mkdir -p /dist \
    && cp _o/7zz.mjs  /dist/7z.mjs \
    && cp _o/7zz.wasm /dist/7z.wasm \
    && sed -i 's/7zz\./7z./g' /dist/7z.mjs \
    && grep -q '7z\.wasm' /dist/7z.mjs \
       || { echo "FATAL: wasm filename reference not patched in 7z.mjs"; exit 1; } \
    && ! grep -q '7zz\.wasm' /dist/7z.mjs \
       || { echo "FATAL: 7zz.wasm reference left unpatched in 7z.mjs"; exit 1; } \
    && ! grep -q '7zz\.mjs'  /dist/7z.mjs \
       || { echo "FATAL: 7zz.mjs reference left unpatched in 7z.mjs"; exit 1; } \
    && [ "$(head -c4 /dist/7z.wasm | od -An -tx1 | tr -d ' \n')" = "0061736d" ] \
    && [ "$(stat -c%s /dist/7z.wasm)" -gt 524288 ] \
    && ls -la /dist

FROM scratch AS exportor
COPY --from=builder /dist /dist
