FROM alpine:latest

RUN apk add --no-cache grafana

COPY ./provisioning /etc/grafana/provisioning

EXPOSE 3000

CMD ["/usr/sbin/grafana-server", "web"]