# Docker base image for Netmiko, NAPALM, Pyntc, Terraform, and Ansible
# Terraform not working hence commented out for now
FROM ubuntu:noble

#Set ENV so that apt will run without expecting interaction
ENV DEBIAN_FRONTEND=noninteractive

RUN ln -fs /usr/share/zoneinfo/Etc/UTC /etc/localtime

# Update apt and add in repositories
RUN apt update \
    && apt install -y --no-install-recommends software-properties-common curl gpg-agent \
#    && curl -fsSL https://apt.releases.hashicorp.com/gpg | apt-key add - \
    && apt-add-repository -y ppa:ansible/ansible \
#    && apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com focal main" \
    && apt update && apt upgrade -y \
# Now fully updated install required packages
    && apt -y --no-install-recommends install python3.12 telnet curl openssh-client nano vim-tiny \
    iputils-ping build-essential libssl-dev libffi-dev python3-pip \
    python3-setuptools python3-wheel python3-netmiko net-tools ansible python3-venv \ 
# terraform \
    && apt clean \
    && rm -rf /var/lib/apt/lists/*

# Create a python venv to avoid issues with sytem wide packages and clashes with installed packages
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# No longer need --break-system-packages thanks to venv
RUN pip3 install pyntc \
    && pip3 install napalm \
    && echo "KexAlgorithms diffie-hellman-group1-sha1,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1" > /root/.ssh/config \
    && echo "Ciphers 3des-cbc,aes128-cbc,aes128-ctr,aes256-ctr" >> /root/.ssh/config \
    && chown -R root /root/.ssh/ \
    && ln -sf /usr/bin/python3.12 /usr/bin/python3

VOLUME [ "/root", "/etc", "/usr" ]
CMD [ "sh", "-c", "cd; exec bash -i" ]
