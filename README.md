# WebDetector

**Sistema de Detecção de Ataques em Aplicações Web Utilizando Machine Learning**

Projeto desenvolvido como Trabalho de Conclusão de Curso (TCC) de Ciência da Computação da Universidade Regional Integrada do Alto Uruguai e das Missões (URI) — Campus Erechim/RS.

O WebDetector é uma ferramenta acadêmica de avaliação de segurança de aplicações web. Integra aprendizado de máquina, testes dinâmicos controlados e análise estática de código para auxiliar na identificação de requisições suspeitas e na investigação de possíveis vulnerabilidades, com foco em SQL Injection (SQLi) e Cross-Site Scripting (XSS).

## Funcionalidades

- Criação de cenários de avaliação e descoberta de rotas por meio do OpenAPI.
- Classificação de requisições como válidas ou anômalas.
- Classificação de conteúdo como normal, SQL Injection ou XSS.
- Avaliação dinâmica de aplicações locais e análise das evidências HTTP.
- Varredura de operações da aplicação e análise estática de código com Semgrep.
- Dashboard, monitoramento, comparação de cenários e exportação de relatórios em PDF.
- Aplicação de laboratório ChegaLogo, que simula uma transportadora.

> A classificação de um conteúdo como malicioso não comprova, por si só, a existência de uma vulnerabilidade. O sistema utiliza evidências adicionais da execução para apoiar essa avaliação.

## Tecnologias

| Componente | Tecnologias |
| --- | --- |
| Interface WebDetector | React, TypeScript, React Router, Tailwind CSS e Flowbite |
| API WebDetector | Node.js, Express, TypeScript e Zod |
| Aprendizado de máquina | Python, Flask, scikit-learn, pandas, NumPy e Joblib |
| Banco de dados WebDetector | Supabase / PostgreSQL |
| Aplicação ChegaLogo | React, Node.js, Express, SQLite e JWT |
| Avaliação de segurança | OpenAPI, Semgrep e Playwright / Chromium |
| Relatórios | jsPDF e jsPDF-AutoTable |

## Estrutura do repositório

```text
WebDetector-TCC/
├── AppDetector/
│   └── frontend/             # Interface do WebDetector
├── backend/                  # API e serviços de avaliação
│   ├── src/
│   ├── scripts/              # Atualização das regras comunitárias
│   └── data/
├── backendML/                # Classificação e treinamento dos modelos
│   ├── app.py
│   ├── ml_api.py
│   ├── evidence_engine.py
│   ├── train_models.py
│   ├── requirements_ml.txt
│   ├── datasets/
│   ├── models/
│   └── avaliacao/
└── ChegaLogo/                # Aplicação de laboratório
    ├── Frontend/
    └── backend/
```

## Pré-requisitos

- Git.
- Node.js 22 (preferencialmente 22.12 ou superior na série 22) ou versão compatível com as dependências do projeto, com npm.
- Python 3.13, com pip (ou versão compatível com as dependências e os modelos serializados).
- Uma instância/projeto Supabase e sua chave secreta de backend.
- Semgrep CLI, para análise estática (opcional para a classificação ML).
- Playwright e Chromium, para verificação de XSS no navegador (opcional).

Os comandos a seguir foram organizados para Windows PowerShell. Execute cada bloco a partir da raiz do repositório em um terminal separado, salvo indicação em contrário.

## 1. Clonar o repositório

```powershell
git clone https://github.com/BuenoCarlos/WebDetector-TCC.git
cd WebDetector-TCC
```

## 2. Configurar o Supabase

Crie um projeto no [Supabase](https://supabase.com/) e obtenha a URL do projeto e uma chave secreta apropriada para uso no servidor.

O backend utiliza quatro tabelas: `scenarios`, `scenario_routes`, `webdetector_assessments` e `webdetector_scan_reports`. O repositório não inclui uma migração SQL oficial. Se você já possui o banco utilizado no TCC, mantenha o esquema existente. Para uma instalação nova, o SQL abaixo é um **esquema inicial proposto com base nas operações do código**, não uma exportação do banco original. Revise-o no SQL Editor antes de utilizar; não execute sobre uma base existente sem conferir sua estrutura.

```sql
create table if not exists public.scenarios (
    id uuid primary key default gen_random_uuid(),
    name text not null,
    description text not null default '',
    base_url text not null,
    attack_types text[] not null,
    defenses jsonb not null default '{}'::jsonb,
    max_requests integer not null default 20,
    duration_seconds integer not null default 60,
    interval_ms integer not null default 2000,
    request_timeout_ms integer not null default 5000,
    created_at timestamptz not null default now()
);

create table if not exists public.scenario_routes (
    id uuid primary key default gen_random_uuid(),
    scenario_id uuid not null references public.scenarios(id) on delete cascade,
    path text not null,
    method text not null check (method in ('GET', 'POST')),
    enabled boolean not null default true,
    unique (scenario_id, path, method)
);

create table if not exists public.webdetector_assessments (
    id uuid primary key default gen_random_uuid(),
    scenario_id uuid not null references public.scenarios(id) on delete cascade,
    route_id uuid not null references public.scenario_routes(id) on delete cascade,
    field text not null,
    outcome text not null,
    report jsonb not null,
    created_at timestamptz not null default now()
);

create table if not exists public.webdetector_scan_reports (
    id uuid primary key default gen_random_uuid(),
    scenario_id uuid not null references public.scenarios(id) on delete cascade,
    status text not null,
    started_at timestamptz not null,
    finished_at timestamptz,
    total integer not null default 0,
    completed integer not null default 0,
    operations jsonb not null default '[]'::jsonb,
    auth_results jsonb not null default '[]'::jsonb,
    error text
);

alter table public.scenarios enable row level security;
alter table public.scenario_routes enable row level security;
alter table public.webdetector_assessments enable row level security;
alter table public.webdetector_scan_reports enable row level security;
```

A aplicação acessa o banco pelo backend com a chave secreta; não é necessário liberar acesso público às tabelas. Nunca coloque a chave no frontend ou no GitHub.

## 3. Executar a API de Machine Learning

**Terminal 1:**

```powershell
cd backendML
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements_ml.txt
python app.py
```

A API será disponibilizada em `http://127.0.0.1:5000`.

Os modelos `request.joblib` e `attack.joblib`, além de `metrics.json`, já estão versionados em `backendML/models/`. Portanto, não é necessário realizar um novo treinamento para iniciar o sistema. Utilize somente modelos de origem confiável, pois arquivos Joblib podem executar código durante a desserialização.

Caso a ativação do ambiente virtual seja bloqueada pelo PowerShell, use diretamente:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements_ml.txt
.\.venv\Scripts\python.exe app.py
```

Em Linux/macOS, a ativação é feita com `source .venv/bin/activate`.

## 4. Executar o backend do WebDetector

**Terminal 2:**

```powershell
cd backend
npm ci
Copy-Item .env.example .env
```

Edite o arquivo `backend/.env`:

```dotenv
PORT=4000
NODE_ENV=development
SUPABASE_URL=https://seu-projeto.supabase.co
SUPABASE_SECRET_KEY=sua_chave_secreta_do_supabase
FRONTEND_URL=http://localhost:3000
WD_ML_URL=http://127.0.0.1:5000
```

Se o arquivo `.env` já existir, não o sobrescreva; apenas confira as configurações.

Inicie o servidor:

```powershell
npm run dev
```

A API estará disponível em `http://localhost:4000/api`.

## 5. Executar o frontend do WebDetector

**Terminal 3:**

```powershell
cd AppDetector/frontend
npm ci
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000).

Por padrão, a interface utiliza `http://127.0.0.1:4000/api`. Para alterar esse endereço, crie um arquivo `AppDetector/frontend/.env` com `VITE_API_URL=http://127.0.0.1:4000/api` e ajuste conforme necessário.

## 6. Executar o backend da ChegaLogo

**Terminal 4:**

```powershell
cd ChegaLogo/backend
npm ci
Copy-Item .env.example .env
```

Edite o arquivo `ChegaLogo/backend/.env`:

```dotenv
PORT=8000
NODE_ENV=development
FRONTEND_URL=http://localhost:3001
JWT_SECRET=substitua_por_um_segredo_aleatorio_de_32_ou_mais_caracteres
```

Para gerar um segredo aleatório, execute:

```powershell
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Copie o valor gerado para `JWT_SECRET`. Se já possuir um `.env`, preserve suas configurações.

```powershell
npm run dev
```

A API estará disponível em `http://localhost:8000`. O SQLite é inicializado automaticamente em `ChegaLogo/backend/data/chegalogo.db`; não é necessário instalar um servidor de banco de dados separado.

A documentação OpenAPI está disponível em [http://localhost:8000/openapi.json](http://localhost:8000/openapi.json) no ambiente de desenvolvimento.

## 7. Executar o frontend da ChegaLogo

**Terminal 5:**

```powershell
cd ChegaLogo/Frontend
npm ci
npm run dev
```

Acesse [http://localhost:3001](http://localhost:3001).

O endereço padrão da API é `http://127.0.0.1:8000/api`. Se necessário, configure `VITE_API_URL` em um `.env` na pasta `ChegaLogo/Frontend`.

## Resumo dos serviços

Mantenha os cinco processos em execução durante a demonstração.

| Serviço | Diretório | Comando para iniciar | Endereço |
| --- | --- | --- | --- |
| WebDetector (interface) | `AppDetector/frontend` | `npm run dev` | http://localhost:3000 |
| WebDetector (API) | `backend` | `npm run dev` | http://localhost:4000 |
| Machine Learning | `backendML` | `python app.py` | http://127.0.0.1:5000 |
| ChegaLogo (interface) | `ChegaLogo/Frontend` | `npm run dev` | http://localhost:3001 |
| ChegaLogo (API) | `ChegaLogo/backend` | `npm run dev` | http://localhost:8000 |

### Verificar a comunicação

Abra os endereços no navegador ou utilize `Invoke-RestMethod` no PowerShell:

```powershell
Invoke-RestMethod http://localhost:4000/api/health
Invoke-RestMethod http://localhost:4000/api/database/test
Invoke-RestMethod http://127.0.0.1:5000/api/ml/health
Invoke-RestMethod http://127.0.0.1:5000/api/ml/metrics
Invoke-RestMethod http://localhost:8000/api/health
Invoke-RestMethod http://localhost:8000/openapi.json
```

A API ML deve retornar `status: ready` no endpoint de saúde. Caso os modelos não possam ser carregados, verifique os arquivos em `models/` e a compatibilidade das versões Python/scikit-learn.

## 8. Configurar a análise estática (Semgrep)

Instale o Semgrep CLI em um ambiente Python compatível com a ferramenta. Exemplo, em um terminal com Python disponível:

```powershell
python -m pip install semgrep
semgrep --version
```

Se o executável não for encontrado pelo backend, localize-o com `Get-Command semgrep` (ou consulte a pasta `Scripts` do ambiente Python usado na instalação). Configure em `backend/.env`:

```dotenv
WD_SEMGREP_BIN=C:/caminho/para/Scripts/semgrep.exe
```

Opcionalmente, configure `WD_SOURCE_ROOT` com o diretório raiz autorizado para análise. Por padrão, o backend utiliza a pasta pai de seu diretório de execução (a raiz do repositório quando iniciado conforme este guia).

**Atenção:** a versão atual do repositório não contém o arquivo obrigatório `backend/security-rules/webdetector.yml`. O diretório `backend/security-rules/` está ignorado pelo Git. Para reproduzir a análise estática do TCC, é necessário recuperar o arquivo original de regras e colocá-lo nesse caminho. Instalar apenas a CLI não é suficiente. A configuração básica e a comunitária dependem desse arquivo.

Para baixar as regras comunitárias adicionais do Semgrep, execute a partir da raiz do repositório:

```powershell
python backend/scripts/baixar_regras_comunidade.py .
```

As regras adicionais serão armazenadas em `backend/security-rules/community/`. O download requer internet; a análise é executada localmente. Reinicie o backend após configurar as regras. A atualização comunitária não recria o arquivo básico `webdetector.yml`.

## 9. Verificação com navegador (Playwright)

Para a confirmação de XSS baseada em evidências do navegador, instale o Chromium pelo Playwright no diretório `backend`:

```powershell
cd backend
npx playwright install chromium
```

No arquivo `backend/.env`, adicione:

```dotenv
WD_ENABLE_BROWSER_XSS=1
```

Reinicie o backend. O uso dessa funcionalidade deve ser restrito à aplicação de laboratório local e a testes autorizados. Mantenha as funcionalidades de laboratório desativadas fora do ambiente de desenvolvimento.

## 10. Utilização do WebDetector

1. Inicie a API ML, o backend e a interface do WebDetector, além dos serviços da ChegaLogo.
2. Abra o WebDetector em `http://localhost:3000` e acesse a criação de cenários.
3. Informe o nome, os parâmetros da avaliação e o endereço base da API local da ChegaLogo: `http://localhost:8000` (não o endereço do frontend).
4. Utilize a descoberta de rotas por OpenAPI e selecione apenas operações autorizadas para avaliação no laboratório.
5. Acompanhe os resultados no monitoramento, analise as evidências e consulte o dashboard, a comparação de cenários e os relatórios.

O WebDetector restringe os destinos dos cenários a endereços HTTP locais (`localhost` ou `127.0.0.1`), com porta explícita. A ChegaLogo contém funcionalidades experimentais que devem permanecer em um ambiente isolado, sem exposição à internet e sem dados reais.

## Machine Learning

A abordagem utiliza classificação supervisionada e representação textual por TF-IDF. A classificação ocorre em duas etapas: identificação de requisições válidas ou anômalas e identificação do tipo de conteúdo (normal, SQLi ou XSS).

Foram avaliados quatro algoritmos: Regressão Logística, Naive Bayes, SVM Linear e Random Forest. A escolha dos modelos disponíveis em `backendML/models/metrics.json` foi realizada pelo F1-score macro no conjunto de validação.

| Etapa | Modelo selecionado | F1 macro (validação) | Acurácia (teste) | F1 macro (teste) |
| --- | --- | ---: | ---: | ---: |
| Requisições | SVM Linear | 99,87% | 99,82% | 99,82% |
| Tipos de conteúdo | Random Forest | 99,70% | 99,89% | 99,47% |

Os valores acima correspondem aos arquivos atualmente versionados, com agrupamento `template`, e não representam garantia de desempenho em aplicações reais ou dados desconhecidos.

### Conjuntos de dados

Os arquivos utilizados no treinamento estão em `backendML/datasets/`: `dataset_request_classifier.csv`, `payload_train.csv` e `payload_test.csv`.

## Limitações e uso responsável

Este sistema é um protótipo acadêmico, desenvolvido para avaliar aplicações locais em ambiente controlado. Não substitui auditorias profissionais, revisão manual, WAF ou outras medidas de segurança. Os resultados dependem dos conjuntos de dados, das regras de análise e das evidências disponíveis. Utilize exclusivamente em sistemas próprios ou com autorização expressa. Não exponha aplicações de laboratório, credenciais ou chaves de acesso em ambientes públicos.

## Autoria

Trabalho de Conclusão de Curso — Ciência da Computação, URI Erechim/RS.

- Carlos Eduardo Bueno — [GitHub](https://github.com/BuenoCarlos)

