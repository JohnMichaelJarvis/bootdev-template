FROM mcr.microsoft.com/devcontainers/base:ubuntu


# Go
RUN curl -LO https://go.dev/dl/go1.25.6.linux-amd64.tar.gz \
&& rm -rf /usr/local/go \
&& tar -C /usr/local -xzf go1.25.6.linux-amd64.tar.gz \
&& rm go1.25.6.linux-amd64.tar.gz


ENV GOROOT=/usr/local/go
ENV GOPATH=/go
ENV PATH=$GOROOT/bin:$GOPATH/bin:$PATH


# Python
RUN apt-get update && apt-get install -y \
python3.12 python3-pip python3-venv


# Rust
RUN curl https://sh.rustup.rs -sSf | sh -s -- -y
ENV PATH=/root/.cargo/bin:$PATH