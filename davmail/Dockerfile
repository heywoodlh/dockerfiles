FROM ghcr.io/linuxserver/baseimage-kasmvnc:fedora41
# `openjfx` (JavaFX 17) is available on all Fedora architectures; the Java 8
# connector package `java-1.8.0-openjdk-openjfx` is x86_64-only and breaks
# arm64 builds. DavMail's launcher only enables JavaFX when it finds
# /usr/lib/jvm/openjfx, which the `openjfx` package provides.
RUN dnf install -y openjfx \
  && dnf install -y https://download.opensuse.org/repositories/home:/mguessan:/davmail/Fedora_41/noarch/davmail-7.2.0-3.1.noarch.rpm

# Run as unprivileged `adc` user
ENV PUID=1000
ENV PGID=1000

COPY davmail.sh /davmail.sh
VOLUME /home/abc/.config/davmail

RUN mkdir -p /defaults \
  && echo "/davmail.sh" > /defaults/autostart

