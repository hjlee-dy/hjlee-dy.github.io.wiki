# gitlab-ce image

`docker-compose.yaml'

```yaml
services:
  gitlab:
    image: 'gitlab/gitlab-ce:17.9.1-ce.0'
    container_name: gitlab-ce
    restart: always
    hostname: 'comsol-ws.local'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'https://comsol-ws.local:40443'
        gitlab_rails['gitlab_shell_ssh_port'] = 40022
        nginx['listen_https'] = true
        nginx['ssl_certificate'] = '/etc/gitlab/ssl/COMSOL-WS.crt'
        nginx['ssl_certificate_key'] = '/etc/gitlab/ssl/COMSOL-WS.key'
    ports:
      - '40080:40080'
      - '40443:40443'
      - '40022:22'
    volumes:
      - '/var/opt/docker/gitlab/config:/etc/gitlab'
      - '/var/opt/docker/gitlab/logs:/var/log/gitlab'
      - '/var/opt/docker/gitlab/data:/var/opt/gitlab'
      - '/var/opt/docker/gitlab/cert/COMSOL-WS.crt:/etc/gitlab/ssl/COMSOL-WS.crt'
      - '/var/opt/docker/gitlab/cert/COMSOL-WS.key:/etc/gitlab/ssl/COMSOL-WS.key'
```