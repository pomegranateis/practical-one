# time-service/Dockerfile
FROM golang:1.23-alpine AS builder

WORKDIR /app

# Copy main go mod files (single module approach)
COPY go.mod go.sum ./

# Download dependencies
RUN go mod download

# Copy all source code
COPY . .

# Build the application
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server ./time-service/main.go

FROM alpine:latest

WORKDIR /app
COPY --from=builder /app/server .

EXPOSE 50052
CMD ["/app/server"]
