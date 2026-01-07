FROM mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm
RUN <<EOF
apt-get update
apt-get install -y apache2 samtools tabix minimap2
chown -R node:node /var/www
npm install -g @jbrowse/cli
EOF
WORKDIR /var/www/html
