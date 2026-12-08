FROM alpine:3.21

ARG TRAEFIK_VERSION=v3.3.4
ARG TARGETARCH=amd64

RUN apk add --no-cache ca-certificates tzdata \
    && wget -qO- "https://github.com/traefik/traefik/releases/download/${TRAEFIK_VERSION}/traefik_${TRAEFIK_VERSION}_linux_${TARGETARCH}.tar.gz" \
       | tar -xz -C /usr/local/bin traefik \
    && chmod +x /usr/local/bin/traefik

COPY docker/traefik/traefik.yml /etc/traefik/traefik.yml
COPY docker/traefik/dynamic.yml /etc/traefik/dynamic.yml

EXPOSE 80

ENTRYPOINT ["traefik"]
CMD ["--configfile=/etc/traefik/traefik.yml"]
