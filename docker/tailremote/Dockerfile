FROM ubuntu:26.04 AS build
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    build-essential cmake pkg-config libssl-dev libwayland-dev wayland-protocols \
    libx264-dev libswscale-dev libavutil-dev
ADD https://github.com/jihchi/tailremote.git#00a1a6320abdc8cb14f512ce3bafd41e5af92583 /src
WORKDIR /src
RUN cmake -S linux -B /build -DTAILREMOTE_X264=ON -DCMAKE_BUILD_TYPE=Release && \
    cmake --build /build --target tailremote -j4

FROM ghcr.io/fcwu/deskduet:8.1.0-ubuntu-26.04-labwc
ENV USER=ubuntu AGENT_API=false
COPY --from=build /build/tailremote /usr/local/bin/tailremote
COPY --from=build /src/web /opt/tailremote/web
COPY --chmod=755 start /usr/local/bin/start-tailremote
COPY tailremote.conf /etc/supervisor/conf.d/tailremote.conf
RUN tailremote --version
