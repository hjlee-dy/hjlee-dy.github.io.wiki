# ACME

[참조:ACME.sh](https://github.com/acmesh-official/acme.sh)

# SELF 인증서

## CA(Certificate Authority) private key 생성

```sh
openssl genrsa -out rootCA.key 4096
```

## CA CSR(Certificate Signing Request) 생성

```sh
openssl req -new -key rootCA.key -out rootCA.csr
openssl req -new -key rootCA.key -out rootCA.csr -subj "/CN=comsol-ws.local" -extensions v3_ca

# 확인
openssl req -text -noout -in rootCA.csr
```

## CA CRT 생성

```sh
openssl x509 -days 36500 -req -in rootCA.csr -signkey rootCA.key -out rootCA.crt -subj "/CN=comsol-ws.local"

# 확인
openssl x509 -text -noout -in rootCA.crt
```

## 서버용 private key 생성

```sh
openssl genrsa -out COMSOL-WS.key 4096
```

## 서버용 CSR 생성

```sh
openssl req -new -key COMSOL-WS.key -out COMSOL-WS.csr -subj "/CN=comsol-ws.local" -extensions v3_req -extfile req_comsol-ws.ini
openssl req -new -key COMSOL-WS.key -out COMSOL-WS.csr -subj "/CN=comsol-ws.local" --addtext "subjectAltName=DNS:*.comsol-ws.local,DNS:comsol-ws.local"
openssl req -new -key COMSOL-WS.key -out COMSOL-WS.csr -config COMSOL-WS.ini

openssl req -text -noout -in COMSOL-WS.csr
```

`req_comsol-ws.ini`

```
[ v3_req ]
subjectAltName=DNS:*.comsol-ws.local,DNS:comsol-ws.local
```

## 서버용 CRT 생성

```sh
openssl x509 -days 36500 -req -in COMSOL-WS.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial -out COMSOL-WS.crt -subj "/CN=comsol-ws.local" -extensions v3_req -extfile req_comsol-ws.ini
openssl x509 -days 36500 -req -in COMSOL-WS.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial -out COMSOL-WS.crt -config COMSOL-WS.ini
openssl x509 -req -in COMSOL-WS.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial -out COMSOL-WS.crt -extfile COMSOL-WS.ini

openssl x509 -text -noout -in COMSOL-WS.crt
```

.cnf

```text
[ req ]
default_bits            = 4096
distinguished_name      = comsol-ws.local
attributes              = req_attributes
x509_extensions         = v3_ca # 자체 서명 인증서 생성 시 필요
req_extensions          = v3_req # CSR 생성 시 필요
string_mask             = utf8only
prompt                  = no

[ comsol-ws.local ]
countryName             = KR
stateOrProvinceName     = Busan
organizationName        = Maritime Business Team
commonName              = comsol-ws.local

[ req_attributes ]

[ v3_ca ]
subjectAltName = DNS:*.comsol-ws.local, DNS:comsol-ws.local
basicConstraints = CA:TRUE
default_days = 36500

[ v3_req ]
subjectAltName = DNS:*.comsol-ws.local, DNS:comsol-ws.local
default_days = 36500
```


## WSL2 Ubuntu 인증서 적용

```sh
sudo docker cp COMSOL-WS.crt gitlab-ce:/etc/gitlab/ssl/COMSOL-WS.crt
sudo docker cp COMSOL-WS.key gitlab-ce:/etc/gitlab/ssl/COMSOL-WS.key
```

`docker-compose.yaml`
```yaml
nginx['enable'] = true
nginx['ssl_certificate']=/etc/gitlab/ssl/COMSOL-WS.crt
nginx['ssl_certificate_key']=/etc/gitlab/ssl/COMSOL-WS.crt
```

```sh
sudo docker exec -it gitlab-ce gitlab-ctl reconfigure
sudo docker restart gitlab-ce
```

```
/etc/hosts
127.0.0.1 COMSOL-WS.local
```

## 정보

```
Country Name (2 letter code) [AU]:KR
State or Province Name (full name) [Some-State]:Busan
Locality Name (eg, city) []:Gangseo-gu
Organization Name (eg, company) [Internet Widgits Pty Ltd]:B
Organizational Unit Name (eg, section) []:B
Common Name (e.g. server FQDN or YOUR name) []:*.comsol-ws.local
Email Address []:B
```