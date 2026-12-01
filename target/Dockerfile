FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    openssh-server \
    sudo \
    python3 \
    docker.io \
    docker-compose-v2 \
    iptables \
    ca-certificates \
    bash \
    && rm -rf /var/lib/apt/lists/*

# Настройка SSH
RUN mkdir -p /var/run/sshd \
    && echo 'root:ansible' | chpasswd \
    && printf 'PermitRootLogin yes\nPasswordAuthentication yes\n' \
       > /etc/ssh/sshd_config.d/99-ansible.conf

# Создаём start.sh непосредственно внутри Linux
RUN printf '%s\n' \
    '#!/bin/bash' \
    'set -e' \
    'echo "Starting Docker Engine..."' \
    'dockerd --host=unix:///var/run/docker.sock --storage-driver=vfs &' \
    'for i in $(seq 1 60); do' \
    '    if docker info >/dev/null 2>&1; then' \
    '        echo "Docker Engine is ready!"' \
    '        break' \
    '    fi' \
    '    sleep 1' \
    'done' \
    'docker info >/dev/null' \
    'echo "Starting SSH server..."' \
    'exec /usr/sbin/sshd -D' \
    > /start.sh \
    && chmod +x /start.sh

EXPOSE 22 9090

CMD ["/bin/bash", "/start.sh"]
