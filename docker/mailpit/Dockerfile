FROM alpine:3.21 AS source

ARG MAILPIT_VERSION=v1.21.8

RUN apk add --no-cache git \
    && git clone --depth 1 --branch ${MAILPIT_VERSION} https://github.com/axllent/mailpit.git /src

FROM node:22-alpine AS ui

WORKDIR /src
COPY --from=source /src /src
RUN npm install && npm run package

FROM golang:1.23-alpine AS build

ARG MAILPIT_VERSION=v1.21.8

WORKDIR /src
COPY --from=ui /src /src
RUN CGO_ENABLED=0 go build -ldflags "-s -w -X github.com/axllent/mailpit/config.Version=${MAILPIT_VERSION}" -o /mailpit

FROM alpine:3.21

RUN apk add --no-cache ca-certificates tzdata

COPY --from=build /mailpit /usr/local/bin/mailpit

EXPOSE 1025 8025

ENTRYPOINT ["/usr/local/bin/mailpit"]
