# nginx-ui-reverse-proxy-sso

Interface web de gestão para um **proxy reverso NGINX de produção em alta disponibilidade**, usando o [Nginx UI](https://github.com/0xJacky/nginx-ui) com **login único (SSO) via Casdoor/OIDC** integrado ao Active Directory.

## O problema

O proxy reverso publica dezenas de sistemas internos (portais, APIs, SSO, painéis). Toda mudança era feita por SSH: editar o `.conf` na mão, rodar `nginx -t`, dar reload e copiar para o outro nó do cluster. Resultado: dependência de poucas pessoas, nenhum histórico de quem mudou o quê e risco de derrubar todos os sites por um erro de digitação.

## A solução

```
 Navegador ──HTTPS──> proxy reverso (NGINX) ──> nginx-ui:9000
                              ▲                      │
                              │                      ├── edita /etc/nginx (config do proxy)
                              │                      ├── docker exec proxy-reverso nginx -t / reload
                              │                      └── lê stub_status via ponte-stub-status
                              │
 Login ──> Casdoor (OIDC) ──> Active Directory (vários domínios, filtro por grupo)

 Nó master  ──(nginx -t + rsync + reload validado)──>  Nó slave      [keepalived / VIP]
```

- O **Nginx UI** roda no seu próprio container e controla o NGINX que roda em **outro container** (o proxy de produção). Ele monta a pasta de config do proxy e executa `nginx -t`/reload dentro dele via `docker.sock`.
- **Login só por SSO**: o Nginx UI usa o Casdoor como provedor OIDC, que autentica nos ADs da empresa. Só entra quem está no grupo autorizado. O admin local tem TOTP obrigatório.
- **Alta disponibilidade**: dois nós com keepalived e IP virtual. Um script sincroniza a config do master para o slave, rodando `nginx -t` **antes** do rsync e validando o reload no slave.
- **Monitoramento**: o painel do Nginx UI mostra o status do NGINX (conexões, requisições) e verifica sites e upstreams periodicamente.

## Arquivos

| Arquivo | Função |
|---|---|
| `docker-compose.yml` | Nginx UI + ponte de status, ligados à rede docker do proxy |
| `ponte-stub-status.conf` | NGINX em modo `stream` que repassa o `stub_status` do proxy para dentro do container do Nginx UI |
| `app.ini.example` | Trechos da configuração: SSO Casdoor, container controlado, checagens |

## Decisões e lições aprendidas

- **`NGINX_UI_DISABLE_BUNDLED_NGINX=true`**: a imagem do Nginx UI traz um NGINX próprio. Desligado, porque o NGINX gerenciado é o do proxy, não o dele.
- **Ponte de status**: o Nginx UI só lê o `stub_status` em `127.0.0.1` dentro do próprio container. Em vez de alterar a imagem, um segundo container com `network_mode: service:nginx-ui` escuta nesse endereço e repassa para o proxy.
- **Bind no IP fixo do master, não no VIP**: se o VIP migrar para o slave, a interface de gestão não "acompanha" para um nó que não tem o Nginx UI.
- **Dados do Nginx UI fora da pasta sincronizada**: o banco e o `app.ini` ficam em `./data`, para o rsync master -> slave levar só a config do NGINX.
- **`docker.sock` é poder de root**: quem controla o Nginx UI controla o host. Por isso o acesso é só via SSO com grupo restrito, e o admin local tem TOTP.
- **Callback do SSO dando 502**: apps OIDC atrás do proxy devolvem cookies grandes (tokens JWT). Se o callback der `502` com `upstream sent too big header`, aumente `proxy_buffer_size 16k; proxy_buffers 4 16k; proxy_busy_buffers_size 32k;`.
- **Backup antes de cada mudança**: cada ajuste em `app.ini`, `docker-compose.yml` e banco foi feito com cópia datada antes, o que deu rollback rápido durante a integração com o Casdoor.

## Requisitos

- Docker e Docker Compose
- Proxy NGINX já rodando em container, numa rede docker externa
- Casdoor (ou outro provedor OIDC) com uma aplicação cadastrada para o Nginx UI
