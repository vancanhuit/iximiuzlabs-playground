# syntax=docker/dockerfile:1
FROM debian:trixie

ARG LAB_USER=laborant

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=UTC

# udev is needed for booting a "real" VM, setting up the ttyS0 console properly
# kmod is needed for modprobing modules
RUN <<EOF
set -euo pipefail

apt-get update
apt-get upgrade -y

apt-get install -y \
  bash-completion \
  bzip2 \
  ca-certificates \
  curl \
  dbus \
  dnsutils \
  file \
  gettext-base \
  git \
  gnupg \
  htop \
  iproute2 \
  iptables \
  iputils-ping \
  kmod \
  locales \
  lsb-release \
  lsof \
  man \
  mtr \
  netcat-openbsd \
  net-tools \
  nftables \
  psmisc \
  socat \
  sudo \
  systemd \
  traceroute \
  tree \
  udev \
  unzip \
  vim \
  wget \
  tmux \
  openssh-server \
  python3-pip \
  python3-venv \
  python3-dev

sed -i.bak -e 's/# \(en_US.UTF-8 UTF-8\)/\1/' /etc/locale.gen
locale-gen
update-locale LANG=en_US.UTF-8

# Doesn't seem to be needed and produces extra noise in journald.
systemctl mask networkd-dispatcher.service

rm -rf /etc/update-motd.d/*
rm -rf /etc/motd
rm -f /.dockerenv

# Create the following files, but unset them.
echo "" > /etc/machine-id && echo "" > /var/lib/dbus/machine-id

echo "root:root" | chpasswd

apt-get autoremove -y
apt-get autoclean -y
apt-get clean -y
rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

curl -fsSL -o /usr/local/bin/websocat https://github.com/vi/websocat/releases/download/v1.14.2/websocat.x86_64-unknown-linux-musl
echo 'cd26f92cb507f620e2d54fe6e126f4dc191f3eee90f2b53bccf07eac0645ec84  /usr/local/bin/websocat' | sha256sum --check
chmod 0755 /usr/local/bin/websocat
EOF

RUN <<EOF
set -euo pipefail

cat >> /etc/ssh/sshd_config <<EOT
HostKey /etc/ssh/ssh_host_ed25519_key
AuthenticationMethods publickey
PrintLastLog no
AddressFamily inet
UseDNS no
MaxAuthTries 50
EOT

systemctl mask sshd-keygen@.service
systemctl mask sshd-keygen.target

# cat >> /lib/systemd/system/ssh.socket <<EOT
#
# [Socket]
# ListenStream=vsock::22
# Accept=yes
# EOT

rm -f /etc/ssh/ssh_host_*

cat <<EOT > /etc/systemd/system/examiner.service
[Unit]
Description=Examiner
After=network.target

[Service]
Type=simple
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin" "HOME=/root" "LAB_USER=$LAB_USER"
ExecStart=/usr/local/bin/examiner
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOT

ln -s /etc/systemd/system/examiner.service /etc/systemd/system/multi-user.target.wants/examiner.service

EOF

RUN <<EOF
set -euo pipefail

USER_ID=1001
USERNAME=$LAB_USER
PASSWORD=$LAB_USER
adduser --disabled-password --gecos "" --shell $(which bash) --uid $USER_ID $USERNAME

echo "$USERNAME:$PASSWORD" | chpasswd

usermod -aG sudo $USERNAME

echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/$USERNAME

chmod 0440 /etc/sudoers.d/$USERNAME
EOF

COPY .vimrc /root/
COPY .tmux.conf /root/


USER $LAB_USER
ENV HOME=/home/$LAB_USER

RUN <<EOF
set -euo pipefail

cat <<'EOT' >> $HOME/.bashrc
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
export LANG=en_US.UTF-8
export EDITOR=/usr/bin/vim
export VISUAL=/usr/bin/vim
export GPG_TTY=$(tty)
EOT

EOF

COPY --chown=$LAB_USER:$LAB_USER .vimrc $HOME
COPY --chown=$LAB_USER:$LAB_USER .tmux.conf $HOME

