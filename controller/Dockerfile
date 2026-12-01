FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    ansible \
    openssh-client \
    sshpass \
    python3 \
    && rm -rf /var/lib/apt/lists/*

# Создаём системную конфигурацию Ansible
RUN mkdir -p /etc/ansible

RUN printf '[defaults]\n\
inventory = /ansible/inventory.ini\n\
host_key_checking = False\n\
interpreter_python = auto_silent\n\
\n\
[ssh_connection]\n\
ssh_args = -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null\n' \
> /etc/ansible/ansible.cfg

RUN chmod 644 /etc/ansible/ansible.cfg

WORKDIR /ansible

CMD ["bash"]
