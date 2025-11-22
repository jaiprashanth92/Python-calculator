FROM alpine:latest

RUN apk add --no-cache prometheus

COPY prometheus.yml /etc/prometheus/prometheus.yml

CMD ["prometheus", "--config.file=/etc/prometheus/prometheus.yml", "--web.listen-address=:9090"]