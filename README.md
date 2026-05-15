# Oracle Database Free — Container Docker

Ambiente local do **Oracle Database Free** via Docker Compose, pronto para desenvolvimento e testes.


## Como subir o container

### 1. Clone o repositório

```bash
git clone <url-do-repositorio>
cd <nome-do-projeto>
```

### 2. Configure as variáveis de ambiente

Copie o arquivo de exemplo e preencha com seus valores:

```bash
cp docker/.env.dev .env
```

### 3. Suba o container

```bash
docker compose up -d
```

### 4. Verifique se o container está rodando

```bash
docker compose ps
```

### 5. Acompanhe os logs (opcional)

```bash
docker compose logs -f database-oracle-free
```

Quando aparecer a mensagem abaixo, o banco está pronto para uso:

```
DATABASE IS READY TO USE!
```

### Parar o container

```bash
docker compose down
```

> Para remover também os dados persistidos:
> ```bash
> docker compose down -v
> ```
> Ou apague manualmente a pasta `./database`.

---

## Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto com as variáveis abaixo:

| Variável | Descrição | Exemplo |
|---|---|---|
| `APP_NAME` | Nome da aplicação (usado no nome do container) | `meu-projeto` |
| `DB_PORT` | Porta local mapeada para o Oracle (1521) | `1521` |
| `ORACLE_PASSWORD` | Senha dos usuários `SYS` e `SYSTEM` | `SenhaForte123` |
| `APP_USER` | Usuário de aplicação criado automaticamente | `app_user` |
| `APP_USER_PASSWORD` | Senha do usuário de aplicação | `SenhaApp123` |

### Exemplo de `.env`

```env
APP_NAME=meu-projeto
DB_PORT=1521
ORACLE_PASSWORD=SenhaForte123
APP_USER=app_user
APP_USER_PASSWORD=SenhaApp123
```

> **Nunca versione o arquivo `.env` com senhas reais.** Certifique-se que ele está no `.gitignore`.

---

## Imagem utilizada

- **Imagem:** [`gvenzl/oracle-free:latest`](https://hub.docker.com/r/gvenzl/oracle-free)
- **Mantida por:** [Gerald Venzl](https://github.com/gvenzl/oci-oracle-free) — imagem não-oficial, leve e amplamente usada pela comunidade

---

## Tecnologias

- [Oracle Database Free](https://www.oracle.com/database/free/)
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)