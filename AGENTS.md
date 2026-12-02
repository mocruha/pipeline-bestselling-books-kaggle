# AGENTS.md

## O projeto

Pipeline medalhão de rankings mensais de bestsellers do Kaggle: ingestão com **dlt** em DuckDB (**bronze**), transformação com **dbt** (**silver**). **gold** (star schema) ainda não existe — é a próxima etapa.

- Prosa (docs, commits, PRs) em **PT-BR**; identificadores, chaves de config e nomes de modelo em **inglês**.
- Python gerido por **uv** (3.14). Nunca `pip` nem `python` cru: sempre `uv run ...`.
- Não há CI, linter, formatter, mypy nem pytest neste repo. O feedback é local: os comandos e o checklist abaixo.

## Comandos

Ordem canônica, a partir da raiz do repo:

    uv sync
    uv run python src/get_kaggle.py        # Kaggle -> data/raw/*.csv
    uv run python src/ingestion_duckdb.py  # CSV -> data/bronze/bestselling_books.duckdb
    cd transform && uv run dbt build --profiles-dir ~/.dbt   # -> transform/dev.duckdb, schema silver

- Rode o dbt **de dentro de `transform/`**: o `attach` do profile é caminho relativo a ele.
- O profile não vive no repo. `~/.dbt` é o default do dbt, então `--profiles-dir ~/.dbt` só deixa explícito de onde ele vem.
- O `file_glob` da ingestão casa com o nome exato `international_bestsellers_dataset.csv`. Se a fonte renomear, o dlt escreve 0 linhas **sem erro** — confira a contagem no bronze depois de rodar.

Consulta ad-hoc (o caminho do `ATTACH` é relativo ao diretório onde você está):

    duckdb -readonly data/bronze/bestselling_books.duckdb "select count(*) from bronze.b_bestselling_books"
    duckdb -readonly transform/dev.duckdb -c "ATTACH 'data/bronze/bestselling_books.duckdb' AS bronze (READ_ONLY);
      select * from silver.stg_bronze__bestselling_books limit 10"

## Pré-requisitos fora do repositório

- `~/.dbt/profiles.yml` **não está versionado**. Profile `transform`, target `dev` (`path: dev.duckdb`, threads 1) e `prod` (threads 4), ambos com `attach: [{path: "../data/bronze/bestselling_books.duckdb", alias: bronze, read_only: true}]`. Se faltar, `dbt build` falha antes de rodar qualquer modelo.
- DuckDB CLI precisa ser do **mesmo major** do `duckdb` do venv (hoje 2.0.0). Major divergente não abre arquivo escrito pelo Python (`IO Error: Trying to read a database file with version number 69, but we can only read versions between 64 and 68`). Confira com `./scripts/check_duckdb_versions.sh` (esperado: `OK: majors alinhados.`). Instale o binário oficial do tarball — receita no `README.md` — e **não** o pacote PyPI `duckdb-cli`, travado em 1.5.6.

## Regras de camada

- Cada camada só lê da imediatamente anterior: bronze → silver → gold. Nada pula etapa.
- Silver é **1:1 com o bronze**: uma linha do bronze vira exatamente uma no silver. Sem `group by`, sem `join`, sem `distinct`. Se você começou a agregar, isso é gold.
- Silver é `view` (barato, nunca fica *stale*). Gold é onde se materializa `table` e onde nascem dimensões, fatos e chaves substitutas (`md5`).
- Só `stg_*` chama `source()`. Gold consome `ref()`, nunca a source.
- Nome de modelo de staging: `stg_<source>__<entidade>` (dois underscores).
- Schema = nome da camada (`silver`, `gold`), sem prefixo `main_` (`macros/generate_schema_name.sql`).
- Preserve a coluna crua ao lado da conformada: `author_raw`, `nationality_raw`, `gender_raw`. Custa quase nada num view e permite reconciliar qualquer limpeza.
- Macro nova só quando o mesmo padrão se repete em 3+ colunas — foi o caso de `first_token` e `has_multiple_tokens`, ambas em `macros/first_token.sql`.
- Estilo SQL: CTEs em estágios (`source` → `typed` → `flattened`), keywords minúsculas, `as` alinhados, `select *` só na leitura da source e na projeção final.

## Armadilha do dbt-duckdb

`transform/models/staging/_sources.yml` mantém `schema: bronze` **de propósito**. Quando `schema == target.schema` (`main`), o dbt-duckdb colapsa o caminho para `bronze.main.*`, que não existe. O caminho real é `bronze.bronze.b_bestselling_books` (o dlt escreve no dataset `bronze`). Não "simplifique" esse valor.

## Fatos do dataset

- Grão / chave natural: `(date, country, rank)` — uma linha = uma posição (1–10) da lista mensal de um país. No silver a coluna se chama `list_date`. Sem duplicatas no grão.
- `_dlt_id` é a chave técnica do dlt (hash de linha, única). Não é chave de negócio.
- `entry_id` **não é FK**: atributo degenerado e não confiável. O prefixo embute mês e país da planilha de origem, em **dois formatos** (`2022-02Bulgaria591`, `2019_09Germany591` — 770 linhas). Das 7909, 1400 divergem no mês na comparação posicional (`substr(entry_id, 1, 7)` — número inflado justamente pelas 770 com `_`) e 650 não têm o país da própria linha em nenhuma posição do id. Nunca faça join por ele.
- O dlt lê o CSV sem tipagem: `date` chega `varchar` (por isso o `cast(... as date)`), e campos que eram multivalorados vieram achatados numa string só, com `;` **e** `,` (`m; w`, `m, m`), com repetições (`United States; United States`) e nulos (`gender`: 346 multivaloradas, 10 nulas; `author`: 271 multivalorados, nenhum nulo). É por isso que o silver existe.
- Fonte: `mnkaggler/international-bestselling-books-market-trends` via `kagglehub` (sem token no repo). Cobertura: 2013-06 a 2022-12, 45 países.

## Python em `src/`

Estilo atual do repo: scripts rasos, executáveis de ponta a ponta — sem funções, classes, type hints, docstrings ou logging; saída por `print()`; aspas duplas; linhas curtas (~63 colunas hoje). Caminhos sempre ancorados em `Path(__file__)`, nunca no CWD.

## Antes de dizer "pronto"

1. `cd transform && uv run dbt build --profiles-dir ~/.dbt` sem erro e com todos os testes passando (é o único gate automatizado do projeto).
2. `./scripts/check_duckdb_versions.sh` → `OK: majors alinhados.` se você abriu ou reescreveu algum `.duckdb`.
3. Mexeu em silver? `tests/assert_silver_row_count_matches_bronze.sql` (paridade) e `tests/assert_silver_grain_is_unique.sql` (grão) continuam válidos. Teste é contrato, não decoração: cada um responde "qual pressuposto, se quebrado, faria um analista errar?".
4. Rodou a ingestão? O silver reflete o bronze novo e a contagem de linhas bate.

## Dados — o que nunca fazer

- **Nunca commitar nada de `data/`** (CSV cru, `.duckdb`). É gitignored de propósito.
- **Nunca editar um `.duckdb` na mão** nem rodar `UPDATE`/`INSERT`/`DELETE` no bronze para corrigir dado: corrija o modelo de silver ou regere o bronze com `uv run python src/ingestion_duckdb.py`. O bronze é imutável — o dbt o anexa `read_only` justamente para não ter permissão de escrita.
- Contagens (7909 linhas; 1400 de mês e 650 de país no `entry_id`) são do dataset atual: se a fonte mudar, re-meça antes de reafirmar qualquer número.

## Ações que exigem minha confirmação antes de executar

- Criar ou alterar `~/.dbt/profiles.yml` (fora do repo, sem versionamento).
- Trocar versão do DuckDB CLI, do `duckdb` do venv, ou qualquer dependência do `pyproject.toml`.
- Mudar `target: dev` para `prod`, ou criar `prod.duckdb`.
- `dbt clean`, apagar qualquer `.duckdb` ou `data/`, `git reset --hard`, force push, apagar branch.

## Git

- Branch: `<agente>/<tipo>/<kebab-case>` (`opencode/feat/silver-layer`, `pi/fix/ingest-glob`), como no AGENTS.md global — o prefixo é o único registro de qual agente fez o quê. `omp` foi aposentado.
- Commit: Conventional Commits minúsculo, escopo quando ajuda — `feat:`, `fix:`, `chore(duckdb):`. Sem corpo, sem referência de ticket.
- PR via `gh` entra como **merge commit**, não squash.
- Confira `git config user.name` antes de commitar: hoje está `mocruha-agent[bot]`, e o histórico tem três identidades suas misturadas.

## Num clone limpo, estes caminhos não existem

`data/` · `~/.dbt/profiles.yml` · `.venv/` · `transform/dev.duckdb` · `transform/logs/` · `transform/target/` · `skills/` · `.hermes/` · `.qwen/` (cache de harness). Regere tudo com os comandos acima; dentro de `transform/`, `dev.duckdb`, `logs/` e `target/` são descartáveis. Nota: o `.gitignore` lista `scripts/` e `.python-version`, mas os dois já estão rastreados, então a regra não se aplica a eles.
