# Projeto Korp — Desafio Técnico

Implementação completa do desafio técnico da Korp, cobrindo:

- **Parte 1** — Serviço HTTP em Go + Docker + Nginx
- **Parte 2** — Monitoramento com Prometheus e Grafana
- **Parte 3** — Automação com Ansible

---

## Estrutura do Projeto

```
projeto-korp/
├── app/
│   ├── main.go              # Serviço HTTP em Go
│   ├── go.mod / go.sum
│   └── Dockerfile           # Multi-stage build
├── nginx/
│   └── conf.d/
│       └── http-server-projeto-korp.conf   # Proxy reverso
├── prometheus/
│   └── prometheus.yml       # Scrape config
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/datasources.yml
│   │   └── dashboards/dashboards.yml
│   └── dashboards/
│       └── http-server-projeto-korp-dashboard.json
├── ansible/
│   ├── playbook.yml         # Playbook principal
│   ├── inventory.ini
│   ├── requirements.yml
│   └── roles/
│       ├── docker/tasks/main.yml    # Instala Docker
│       ├── app/tasks/main.yml       # Build + compose + validação
│       └── monitoring/tasks/main.yml # Valida Prometheus/Grafana
└── docker-compose.yml
```

---

## Parte 1 — Serviço e Infraestrutura

### Serviço HTTP (`app/main.go`)

- Escrito em **Go**, escuta na porta **8080**
- Endpoint `GET /projeto-korp` → retorna JSON com nome e horário UTC dinâmico
- Endpoint `GET /health` → health check
- Endpoint `GET /metrics` → métricas no formato Prometheus

### Dockerfile

Build **multi-stage**: compilação em `golang:1.21-alpine` e execução em `alpine:3.19` (imagem mínima, usuário não-root).

### Rede Docker

Rede bridge `korp-network` criada via Docker Compose.

### Docker Compose — Parte 1

| Container | Porta host | Porta interna |
|---|---|---|
| `http-server-projeto-korp` | — | 8080 |
| `nginx` | 80 | 80 |

O serviço Go **não expõe portas ao host** — acesso somente via NGINX.

### Teste

```bash
curl http://localhost:80/projeto-korp
```

Resposta esperada:
```json
{"nome":"Projeto Korp","horario":"2024-01-15T12:00:00Z"}
```

---

## Parte 2 — Monitoramento

### Métricas expostas pelo serviço

| Métrica | Tipo | Descrição |
|---|---|---|
| `service_up` | Gauge | 1 = serviço UP, 0 = DOWN |
| `http_requests_total` | Counter | Total de requisições (labels: method, endpoint, status) |

### Componentes adicionados

| Container | Porta host | Função |
|---|---|---|
| `prometheus` | 9090 | Coleta métricas a cada 15s |
| `grafana` | 3000 | Visualização (admin/admin) |

### Dashboard Grafana (provisionado automaticamente)

- **Disponibilidade do Serviço** — painel stat (UP/DOWN)
- **Total de Requisições** — contador acumulado
- **Taxa de Requisições** — req/s nos últimos 5 minutos
- **Volume por Endpoint** — série temporal por endpoint e status HTTP
- **Disponibilidade ao Longo do Tempo** — série temporal de `service_up`

---

## Parte 3 — Automação com Ansible

### Pré-requisitos

```bash
# Instalar Ansible
pip install ansible

# Instalar coleção community.docker
ansible-galaxy collection install -r ansible/requirements.yml
```

### Executar o playbook completo

```bash
ansible-playbook -i ansible/inventory.ini ansible/playbook.yml
```

> Um único comando provisiona **todo** o ambiente:
> instala Docker → cria rede → builda imagem → sobe containers → valida serviço → valida monitoramento.

### Roles

| Role | Responsabilidade |
|---|---|
| `docker` | Instala Docker Engine + Compose Plugin (Debian/Ubuntu) |
| `app` | Cria rede, builda imagem, sobe Docker Compose, valida HTTP e exibe resposta |
| `monitoring` | Aguarda e valida Prometheus e Grafana |

---

## Acesso aos Serviços

| Serviço | URL |
|---|---|
| Aplicação (via NGINX) | http://localhost:80/projeto-korp |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 (admin/admin) |

---

## Escolhas Técnicas

- **Go stdlib + prometheus/client_golang**: mínimo de dependências externas, sem framework.
- **Multi-stage Dockerfile**: imagem final ~15 MB, sem toolchain Go.
- **Usuário não-root no container**: boa prática de segurança.
- **Prometheus scrape via service name**: resolução de nome via rede Docker interna.
- **Grafana provisionado via arquivos YAML/JSON**: dashboard e datasource configurados automaticamente, sem intervenção manual.
- **Ansible com roles**: separação de responsabilidades, reutilizável e legível.
