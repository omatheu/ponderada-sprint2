# Ponderada Sprint 2 - Asis Tax Tech

## Pré-requisitos

- Docker e Docker Compose instalados
- Python 3.11+ (para rodar testes localmente)
- JMeter (opcional, para testes de carga)

## Como Rodar

```bash
# 1. Subir a aplicação + banco de dados
docker compose up --build

# 2. Acessar a API
# http://localhost:8000
# http://localhost:8000/docs  (Swagger UI)

# 3. Rodar os testes (em outro terminal)
pip install -r requirements.txt
pytest tests/ -v
```

## Estrutura do Lab

```
asis-bd-lab/
├── app/
│   ├── main.py        ← API com endpoints v1 (bugados) e v2 (corrigidos)
│   ├── models.py      ← Modelos: Produto, NotaFiscal, ItemNota
│   ├── schemas.py     ← Validação Pydantic
│   └── database.py    ← Conexão PostgreSQL
├── tests/
│   ├── test_01_volumetria.py      ← RNF: Disponibilidade (paginação, limites)
│   └── test_04_seguranca.py       ← RNF: Confidencialidade (SQL Injection, auth)
└── jmeter/
    └── load_test.jmx  ← Plano JMeter para teste de carga
```

## Documentação dos Business Drivers

### 2. Mapa de Direcionadores de Negócio (ASIS TaxTech)

No contexto da ASIS TaxTech, cujo core é a combinação de conhecimento fiscal profundo com tecnologia e automação, o Mapa de Direcionadores de Negócio traduz as prioridades estratégicas da empresa em requisitos mensuráveis que podem ser verificados por código. Em um cenário API First, em que a API é o principal contrato de acesso à lógica de negócios, esses direcionadores funcionam como uma ponte entre a visão de negócio (confiabilidade fiscal, rastreabilidade, desempenho, resiliência e escalabilidade operacional) e a implementação técnica (testes automatizados, monitoração, métricas e análise de código).

Dentro do projeto “Obter sistemas resilientes, com controle de qualidade baseado em código, como ativo de software”, o mapa organiza de forma estruturada quais aspectos de valor para o parceiro — como qualidade, estabilidade, auditabilidade e velocidade de entrega — serão protegidos e evidenciados por testes automatizados, esteira de CI/CD e ferramentas de análise. Cada direcionador de negócio é definido com uma descrição de valor para a ASIS e seus clientes, acompanhado de indicadores numéricos e critérios objetivos, permitindo que a qualidade deixe de ser apenas um atributo subjetivo e passe a ser um ativo de software verificável, reproduzível e reutilizável em outros módulos da plataforma.

| Código | Direcionador de Negócio                                       | Descrição (negócio)                                                                                     | Indicador mensurável (pode ser codificado)                                                                                   |
| ------ | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| DN1    | Confiabilidade do processamento fiscal (Accuracy & Integrity) | Garantir que os resultados fiscais (ex.: SPED) estejam corretos, íntegros e consistentes entre visões.  | ≥ 99,9% dos arquivos processados sem divergência entre sintético e analítico; 0 erros de estrutura (`cabecalho == dados`).   |
| DN2    | Resiliência do processamento assíncrono                       | O processamento de arquivos grandes deve completar mesmo sob falhas pontuais ou lentidão.               | ≥ 99% dos processos assíncronos encerrados em estado `CONCLUIDO` ou `FALHA_CONTROLADA`; 0 processos “presos” > X minutos.    |
| DN3    | Disponibilidade e previsibilidade da API (API First)          | Garantir que clientes consigam integrar e operar via API com contrato estável e respostas padronizadas. | Disponibilidade da API ≥ 99,5%; 0 breaking changes de contrato detectados pelos testes de contrato (TAPI) na pipeline de CI. |
| DN4    | Escalabilidade operacional sem aumento proporcional de custo  | Aumentar volume de arquivos/clientes sem crescer o esforço manual de suporte na mesma proporção.        | ≥ 90% dos cenários de validação cobertos por testes automatizados; redução de chamados manuais por processamento em ≥ X%.    |
| DN5    | Rastreabilidade e auditabilidade dos resultados               | Permitir rastrear qualquer erro ou resultado até o arquivo/linha/campo de origem.                       | 60% dos resultados sintéticos possuem analítico associado; 60% dos processos possuem `processoId` e `auditoriaId` válidos.   |
| DN6    | Monitoramento de desempenho e cumprimento de SLA de resposta  | Detectar e sinalizar lentidão antes de impactar a operação dos clientes.                                | P90 do tempo de resposta das operações críticas ≤ 10.000 ms; alertas gerados quando latência > 130% do SLA definido.         |

Neste lab, escolhemos focar em **2 direcionadores de negócio**:

- **DN3 — Disponibilidade e previsibilidade da API**, implementado aqui como RNF de **Disponibilidade**.
- **Segurança e confidencialidade dos dados fiscais** (extensão de DN1/DN5), implementado aqui como RNF de **Confidencialidade**.

### Mapa dos Drivers deste Lab (2 RNFs)

| RNF / Driver | Bug (v1) | Fix (v2) | Teste automatizado |
|--------------|----------|----------|--------------------|
| **Disponibilidade** | `GET /v1/notas` retorna todas as notas sem paginação, podendo derrubar o serviço com 50k+ registros | `GET /v2/notas` com paginação (`limit/offset`), limite máximo por página e eager loading | `tests/test_01_volumetria.py` (classes `TestDisponibilidadeBugV1` e `TestDisponibilidadeFixV2`) |
| **Confidencialidade** | `GET /v1/notas/busca` vulnerável a SQL Injection, sem validação de CNPJ nem autenticação forte | `GET /v2/notas/busca` com validação de CNPJ e query segura + fluxo de autenticação JWT (`/v2/auth/token`, `/v2/notas/protegido`) | `tests/test_04_seguranca.py` (classes `TestConfidencialidadeBugV1` e `TestConfidencialidadeFixV2`) |

## Endpoints

### Versão v1 (com bugs intencionais)
- `GET /v1/notas` — Lista notas SEM paginação
- `GET /v1/notas/{id}` — Busca nota SEM log estruturado
- `PUT /v1/produtos/{id}/estoque` — Atualiza estoque SEM lock
- `GET /v1/notas/busca?cnpj=` — Busca notas COM SQL Injection

### Versão v2 (corrigida)
- `GET /v2/notas?limit=20&offset=0` — Lista notas COM paginação
- `GET /v2/notas/{id}` — Busca nota COM correlation ID
- `PUT /v2/produtos/{id}/estoque?version=` — Atualiza COM optimistic locking
- `GET /v2/notas/busca?cnpj=` — Busca COM validação e query segura
- `POST /v2/auth/token` — Autenticação JWT
- `GET /v2/notas/protegido` — Endpoint que requer JWT

## Credenciais de Teste

- **Usuário:** admin
- **Senha:** admin123

## Testes Automatizados — Foco em Disponibilidade e Confidencialidade

### 1. Mapa dos Business Drivers (2 RNFs)

- **Contexto**
  - **Domínio**: processamento de notas fiscais eletrônicas (NF-e) para múltiplos clientes.
  - **Serviço analisado**: API FastAPI em `app/main.py`, com endpoints v1 (bugados) e v2 (corrigidos).

- **RNF — Disponibilidade**
  - **Definição**: a API deve permanecer acessível e responsiva mesmo com dezenas de milhares de notas fiscais.
  - **Riscos de negócio**:
    - Um único `GET /v1/notas` sem paginação pode consumir CPU/memória e causar indisponibilidade.
  - **Requisitos não funcionais**:
    - **RNF-DISP-01**: toda listagem de notas deve ter paginação (`limit/offset`).
    - **RNF-DISP-02**: deve existir limite máximo de registros por página para proteger o serviço.
  - **Implementação no código**:
    - `GET /v1/notas`: versão que ameaça a disponibilidade (sem paginação).
    - `GET /v2/notas`: versão que atende aos RNFs com paginação e limites.
  - **Testes associados**:
    - Arquivo `tests/test_01_volumetria.py`:
      - `TestDisponibilidadeBugV1.*` → expõem o risco da v1.
      - `TestDisponibilidadeFixV2.*` → validam o atendimento do RNF na v2.

- **RNF — Confidencialidade**
  - **Definição**: dados fiscais sensíveis só podem ser acessados por clientes/usuários autorizados.
  - **Riscos de negócio**:
    - SQL Injection em `GET /v1/notas/busca` pode expor todas as notas fiscais de todos os clientes.
    - Falhas de autenticação podem permitir acesso indevido.
  - **Requisitos não funcionais**:
    - **RNF-CONF-01**: parâmetros usados em consultas devem ser validados e passar por queries seguras/parametrizadas.
    - **RNF-CONF-02**: endpoints sensíveis devem exigir autenticação forte (JWT).
  - **Implementação no código**:
    - `GET /v1/notas/busca`: vulnerável a SQL Injection.
    - `GET /v2/notas/busca`: validação de CNPJ e ORM com filtro seguro.
    - `POST /v2/auth/token` e `GET /v2/notas/protegido`: fluxo de autenticação JWT.
  - **Testes associados**:
    - Arquivo `tests/test_04_seguranca.py`:
      - `TestConfidencialidadeBugV1.*` → expõem as vulnerabilidades da v1.
      - `TestConfidencialidadeFixV2.*` → validam as proteções da v2.

### 2. Estratégia e Massa de Testes (RNFs)

- **Escopo**
  - **Inclui**: cenários relacionados a Disponibilidade e Confidencialidade.
  - **Exclui**: rastreabilidade e concorrência (testes removidos/relevância menor para a atividade).

- **Estratégia para Disponibilidade**
  - **Objetivo**: garantir que consultas de notas não derrubem o serviço.
  - **Testes automatizados (pytest)** — `tests/test_01_volumetria.py`:
    - Verificar que a v1 retorna todos os registros de uma vez (anti-exemplo).
    - Garantir que a v2:
      - Limita o número de registros por padrão (`limit` padrão 20).
      - Respeita o `limit` informado.
      - Implementa `offset` sem sobreposição entre páginas.
      - Rejeita `limit` muito grande (> 100) e inválido (< 1).
  - **Massa de dados**:
    - Fixtures `seed_notas` e `seed_produtos` em `tests/conftest.py` criam volume de notas e produtos para simular cenário realista.
  - **Complementar (opcional)**:
    - Uso do plano JMeter `jmeter/load_test.jmx` para simular múltiplos usuários chamando `GET /v2/notas?limit=20` e medir tempo de resposta/erros.

- **Estratégia para Confidencialidade**
  - **Objetivo**: evitar vazamento de dados fiscais por SQL Injection ou autenticação insegura.
  - **Testes automatizados (pytest)** — `tests/test_04_seguranca.py`:
    - Demonstrar que a v1:
      - Aceita payloads de SQL Injection e CNPJ inválido.
    - Validar que a v2:
      - Bloqueia SQL Injection (`422` para CNPJ fora do formato).
      - Valida rigorosamente o formato do CNPJ (14 dígitos numéricos).
      - Retorna apenas notas do CNPJ informado.
      - Exige JWT válido para acessar `/v2/notas/protegido`.
      - Rejeita requests sem token ou com token inválido.
      - Gera token funcional para credenciais corretas e falha com credenciais inválidas.
  - **Massa de dados**:
    - `seed_notas` cria múltiplos CNPJs de emitente para verificar isolamento entre clientes.
    - Usuário de teste `admin/admin123` representa um operador autorizado.

### 3. Codificação como Documentação de Testes

- **Ideia central**
  - Os RNFs de Disponibilidade e Confidencialidade são expressos como testes automatizados, atuando como documentação executável.

- **Disponibilidade como código**
  - Arquivo `tests/test_01_volumetria.py`:
    - A seção `TestDisponibilidadeBugV1` documenta, em forma de teste, o comportamento perigoso da v1.
    - A seção `TestDisponibilidadeFixV2` define em código os critérios de aceitação do RNF de Disponibilidade (limites, paginação, comportamento esperado).

- **Confidencialidade como código**
  - Arquivo `tests/test_04_seguranca.py`:
    - `TestConfidencialidadeBugV1` mostra explicitamente como um atacante poderia explorar a v1.
    - `TestConfidencialidadeFixV2` descreve em código os controles necessários (validação de input, SQL segura, autenticação).

- **Mapa RNF → Teste**
  - **RNF-DISP-01 / RNF-DISP-02**:
    - `test_v2_paginacao_padrao_20`
    - `test_v2_paginacao_com_limit`
    - `test_v2_paginacao_com_offset`
    - `test_v2_limite_maximo_100`
    - `test_v2_limit_minimo_1`
  - **RNF-CONF-01**:
    - `test_v2_sql_injection_bloqueado`
    - `test_v2_valida_formato_cnpj`
    - `test_v2_busca_retorna_apenas_cnpj_especifico`
  - **RNF-CONF-02**:
    - `test_v2_autenticacao_sem_token`
    - `test_v2_autenticacao_token_invalido`
    - `test_v2_autenticacao_token_valido`
    - `test_v2_login_credenciais_invalidas`

## Relatório de Execução

- **Ambiente de execução**
  - Aplicação e banco rodando via `docker compose up --build`.
  - Testes executados localmente com Python 3.11+.

- **Comandos utilizados**
  - Subir o ambiente:
    - `docker compose up --build`
  - Rodar os testes automatizados:
    - `pip install -r requirements.txt`
    - `pytest tests/ -v`

- **Resultados esperados**
  - Todos os testes de **Disponibilidade** em `tests/test_01_volumetria.py` passam, mostrando que:
    - A versão v1 viola os RNFs (retorna tudo sem paginação).
    - A versão v2 atende aos RNFs (limites de `limit`, `offset`, validação de faixa).
  - Todos os testes de **Confidencialidade** em `tests/test_04_seguranca.py` passam, evidenciando que:
    - A versão v1 é vulnerável (aceita SQL Injection e CNPJ inválido).
    - A versão v2 protege os dados (validação de CNPJ, queries seguras, autenticação JWT).

- **Evidências para o relatório**
  - Screenshot do terminal com `pytest tests/ -v` mostrando todos os testes passando.
  - Opcionalmente, screenshot do Swagger (`/docs`) acessando os endpoints v1/v2 para ilustrar o comportamento diferente entre versões.
