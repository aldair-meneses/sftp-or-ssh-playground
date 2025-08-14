FROM ubuntu:24.04

RUN apt-get update && apt-get install -y openssh-server vsftpd openssl sudo rsync unzip curl unzip less vim \
    && mkdir /var/run/sshd && \
    mkdir -p /root/.ssh && \
    chmod 700 /root/.ssh && \
    echo 'root:root' | chpasswd && \
    sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config && \
    sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config
RUN useradd -m -p $(openssl passwd -1 'admin') -s /bin/bash tester && adduser tester sudo
RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/vsftpd.key \
  -out /etc/ssl/certs/vsftpd.pem \
  -subj "/CN=localhost"
COPY vsftpd.conf /etc/vsftpd.conf
EXPOSE 22 21 21100-21110
CMD /usr/sbin/vsftpd /etc/vsftpd.conf & /usr/sbin/sshd -D
