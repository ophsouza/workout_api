
# FastAPI Framework

### O que é o FastAPI?
FastAPI é um framework web moderno, rápido e de alto desempenho, projetado para a criação de APIs com Python 3.6+ usando type hints.  
Ele é fácil de aprender, rápido para desenvolver e ideal para ambientes de produção.

### Código Assíncrono (Async)
Código assíncrono permite que o programa continue executando outras tarefas enquanto espera por uma operação externa (como acesso a banco de dados ou rede) ser concluída, otimizando o desempenho.

# Projeto

## WorkoutAPI

Este projeto é uma API para uma competição de crossfit chamada **WorkoutAPI**, unindo duas paixões: programação e treino.  
A API é simples e prática, com poucas tabelas, desenvolvida para fins educacionais e aprendizado com o FastAPI.

## Diagrama ER (Entidade e Relacionamento)
![MER](/mer.jpg "Modelagem de entidade e relacionamento")

## Stack Utilizada

- **FastAPI (async)**
- **SQLAlchemy**
- **Pydantic**
- **Alembic**
- **PostgreSQL** via **Docker**

## Como Executar o Projeto

Este projeto utiliza Python 3.11.4 com gerenciamento de versões via [pyenv](https://github.com/pyenv/pyenv).

### Ambiente Virtual
```bash
pyenv virtualenv 3.11.4 workoutapi
pyenv activate workoutapi
pip install -r requirements.txt
```

### Banco de Dados com Docker
Certifique-se de ter o [Docker Compose](https://docs.docker.com/compose/) instalado.

```bash
make run-docker
```

### Criar nova migration
```bash
make create-migrations d="nome_da_migration"
```

### Executar migrations
```bash
make run-migrations
```

### Rodar a API
```bash
make run
```

Acesse a documentação interativa em: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

# Desafio Final - Funcionalidades Implementadas

✅ **Filtros nos endpoints (`Query Parameters`)**
- `/atletas?nome=João&cpf=12345678900`

✅ **Customização da resposta do endpoint `/atletas`**
- Exibe apenas os campos: `nome`, `centro_treinamento`, `categoria`

✅ **Tratamento de exceções (`IntegrityError`)**
- Quando CPF duplicado:
```json
{
  "detail": "Já existe um atleta cadastrado com o cpf: 12345678900"
}
```
- Status HTTP: `303 See Other`

✅ **Paginação com `fastapi-pagination`**
- Suporte a `limit` e `offset`:
```http
GET /atletas?limit=10&offset=0
```

# Referências

- [FastAPI](https://fastapi.tiangolo.com/)
- [Pydantic](https://docs.pydantic.dev/latest/)
- [SQLAlchemy](https://docs.sqlalchemy.org/en/20/)
- [Alembic](https://alembic.sqlalchemy.org/en/latest/)
- [Fastapi-pagination](https://uriyyo-fastapi-pagination.netlify.app/)
