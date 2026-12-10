# appinscricao_pos_graduacao

Aplicativo de inscrição de pessoas em eventos, desenvolvido em Java com Spring Boot como projeto da pós-graduação. A API permite cadastrar pessoas e eventos, com filtros, paginação e validações.

## O que o projeto faz

- **Pessoas:** cadastro de pessoas com nome, CPF, e-mail e telefone (CPF e e-mail únicos).
- **Eventos:** cadastro de eventos com nome, data/hora, local, cidade, estado (UF) e quantidade de vagas.
- Listagem paginada com filtros (por nome em pessoas; por nome, cidade e estado em eventos).
- Validação dos dados de entrada com Bean Validation e tratamento de erros padronizado.
- Documentação interativa da API com Swagger/OpenAPI.
- Migrações de banco versionadas com Flyway.

## Stack

- Java 21
- Spring Boot 4.1.1 (Web MVC, Data JPA, Validation)
- PostgreSQL (driver JDBC)
- Flyway (migrações `V1` a `V3`: tabelas `tb_pessoas` e `tb_eventos`)
- SpringDoc OpenAPI (Swagger UI)
- Spring Cloud OpenFeign
- Lombok
- Maven (com wrapper `mvnw`)

## Pré-requisitos

- JDK 21
- Maven 3.9+ (ou o wrapper `./mvnw`)
- PostgreSQL acessível em `localhost:5433` com o banco `inscricoes_db` (ou Docker, veja abaixo)

## Como rodar

### Local

1. Suba um PostgreSQL na porta `5433` com o banco `inscricoes_db`, usuário `postgres` e senha `12345` (valores definidos em `src/main/resources/application.yaml`).
2. Rode a aplicação:

```bash
./mvnw spring-boot:run
```

A API fica disponível em `http://localhost:8080` e a documentação Swagger em `http://localhost:8080/swagger-ui.html`.

> As credenciais do `application.yaml` são valores de desenvolvimento. Para outros ambientes, sobrescreva com variáveis de ambiente: `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` e `SPRING_DATASOURCE_PASSWORD`.

### Com Docker

```bash
docker compose up --build
```

Isso sobe o PostgreSQL 16 (porta `5433`, banco `inscricoes_db`) e a aplicação (porta `8080`). Para parar:

```bash
docker compose down
```

## Endpoints principais

Base: `http://localhost:8080`

### Pessoas — `/api/v1/pessoas`

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| GET | `/api/v1/pessoas?nome={nome}&page=0&size=10` | Lista pessoas (paginado, filtro opcional por nome) |
| GET | `/api/v1/pessoas/{id}` | Busca pessoa por ID (UUID) |
| POST | `/api/v1/pessoas` | Cria pessoa (201). Corpo: `nome`, `cpf`, `email`, `telefone` |
| PUT | `/api/v1/pessoas/{id}` | Atualiza pessoa |
| DELETE | `/api/v1/pessoas/{id}` | Exclui pessoa (204) |

Exemplo de corpo (POST/PUT):

```json
{
  "nome": "João Silva",
  "cpf": "123.456.789-00",
  "email": "joao.silva@email.com",
  "telefone": "(11) 98765-4321"
}
```

### Eventos — `/api/v1/eventos`

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| GET | `/api/v1/eventos?nome={nome}&cidade={cidade}&estado={estado}` | Lista eventos (paginado, filtros opcionais) |
| GET | `/api/v1/eventos/{id}` | Busca evento por ID (UUID) |
| POST | `/api/v1/eventos` | Cria evento (201). Corpo: `nome`, `dataHoraEvento`, `local`, `cidade`, `estado`, `qtde` |
| PUT | `/api/v1/eventos/{id}` | Atualiza evento |
| DELETE | `/api/v1/eventos/{id}` | Exclui evento — apenas eventos futuros (204) |

Exemplo de corpo (POST/PUT):

```json
{
  "nome": "Conferência de Tecnologia 2026",
  "dataHoraEvento": "2026-10-29T14:00:00",
  "local": "Centro de Convenções",
  "cidade": "São Paulo",
  "estado": "SP",
  "qtde": 500
}
```

## Testes

```bash
./mvnw test
```

Hoje o projeto conta apenas com o teste padrão de contexto do Spring Boot (`AppinscricaoApplicationTests.contextLoads`). Não há testes de regra de negócio, de controller ou de integração. O teste de contexto exige o PostgreSQL acessível (o CI usa um serviço PostgreSQL para isso).

## Integração contínua

O workflow de CI (`.github/workflows/ci.yml`) roda `mvn -B test` com JDK 21 e um serviço PostgreSQL 16 (banco `inscricoes_db`, porta `5433`) a cada push e pull request para a `main`. O conteúdo do workflow está no corpo do PR de organização, pois ele precisa ser adicionado pela interface web do GitHub.

## Estrutura do projeto

```
src/main/java/com/aula/pos/appinscricao/
├── AppinscricaoApplication.java
├── config/        # CorsConfig, OpenApiConfig
├── controller/v1/ # PessoaController, EventoController
├── dto/           # PessoaRequest/Response, EventoRequest/Response, ErrorResponse
├── exception/     # ApiException, ResourceNotFoundException, ConflitoRecursoException
├── mapper/        # PessoaMapper, EventoMapper
├── model/         # Pessoa (tb_pessoas), Evento (tb_eventos)
├── repository/    # PessoaRepository, EventoRepository (Spring Data JPA)
└── service/       # PessoaService, EventoService
    └── impl/      # PessoaServiceImpl, EventoServiceImpl (@Primary) e implementações Mock em memória
src/main/resources/
├── application.yaml
└── db/migration/  # V1__create_table_pessoas.sql, V2__adiconar_cpf_tabela_pessoas.sql, V3__create_table_eventos.sql
```

> Observação: existem implementações `Mock` dos serviços (em memória, com dados de exemplo), mas as implementações reais são as ativas — estão marcadas com `@Primary`.
