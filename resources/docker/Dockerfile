FROM golang:1.23 AS build

WORKDIR /go/src/github.com/DIMO-Network/contract-event-processor/
COPY . /go/src/github.com/DIMO-Network/contract-event-processor/

ENV CGO_ENABLED=0
ENV GOOS=linux
ENV GOFLAGS=-mod=vendor

RUN ls
RUN go mod tidy
RUN go mod vendor
RUN make install

FROM gcr.io/distroless/static-debian13:nonroot AS package

LABEL maintainer="DIMO <hello@dimo.zone>"

WORKDIR /

COPY --from=build /go/src/github.com/DIMO-Network/contract-event-processor/target/bin/contract-event-processor .
COPY --from=build /go/src/github.com/DIMO-Network/contract-event-processor/migrations ./migrations

USER nonroot:nonroot

EXPOSE 8888

CMD ["/contract-event-processor"]