FROM ubuntu:24.04

RUN apt-get update && apt-get install -y \
    build-essential cmake git ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY . .

RUN cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
    && cmake --build build

ENV PORT=8080
EXPOSE 8080

CMD ["./build/vet_server"]
