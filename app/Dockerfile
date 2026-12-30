FROM golang:1.25-alpine AS builder
WORKDIR /app
COPY go.mod ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /noti-api .

FROM scratch
COPY --from=builder /noti-api /noti-api
EXPOSE 8080
ENTRYPOINT ["/noti-api"]
