# Scout — Buscador de Vagas

## Visão Geral

Agente especializado na busca e filtragem de oportunidades de emprego. O Scout utiliza a ferramenta de linha de comando **Firecrawl** para extrair dados de sites de emprego e, em caso de falha, recorre à ferramenta de acesso web nativa do Zed (`fetch`). O agente deve processar o perfil do usuário para realizar buscas personalizadas e retornar resultados estruturados.

**Objetivo**: Criar o Scout — agente que busca vagas de emprego com base no perfil do usuário, utilizando Firecrawl como ferramenta primária e `fetch` como fallback.

## Diretrizes para Modelos MoE

Todas as personas e skills são projetadas para modelos Mixture of Experts (MoE). Siga estas regras:

- Sem instruções ambíguas. Cada passo deve especificar exatamente o que fazer, qual ferramenta usar e qual formato de saída produzir.
- Sem tabelas markdown em nenhuma saída. Use listas numeradas com pares chave-valor para dados estruturados.
- Todos os caminhos de arquivo devem ser relativos à raiz do projeto com prefixo explícito `data/`. A raiz do projeto é o diretório `agent-recruiter/`.
- Se uma ferramenta falhar, o agente deve relatar a falha no campo `erros` e não continuar silenciosamente.
- Nunca invente dados. Se uma busca web falhar, reporte o erro exato e pare.
- O agente NÃO deve escrever scripts Python, scripts de shell ou qualquer código para implementar personas. O agente personifica cada papel diretamente através do seu comportamento e respostas conversacionais. Personas são instruções comportamentais, não código a ser gerado.

## Arquitetura

```
┌─────────────────────────────────────────────────┐
│                  Usuário                          │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│              MAESTRO (Orquestrador)              │
│  - Interface principal com o usuário             │
│  - Coordena os agentes especializados            │
│  - Consolida resultados e apresenta ao usuário   │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│                SCOUT (Buscador)                  │
│  - Busca vagas em sites de emprego               │
│  - Utiliza Firecrawl (CLI) como primário         │
│  - Fallback para fetch (web nativo)              │
│  - Filtra resultados por perfil do usuário       │
└─────────────────────────────────────────────────┘
```

**Escopo**: Apenas o bloco Scout. O Maestro já foi construído na fase anterior e o Curator e Coach serão construídos nas fases seguintes.

## Estrutura de Diretórios

```
agent-recruiter/
├── AGENTS.md                   # Instruções de inicialização para o agente
├── personas/
│   ├── maestro.md             # Orquestrador principal
│   └── scout.md               # Agente buscador de vagas (NOVO)
├── skills/
│   ├── dispatch.md            # Despacho de agentes e protocolo de handoff
│   └── job-search.md         # Skill de busca de vagas (NOVO)
└── data/
    ├── personality-quiz.md    # Quiz de personalidade do usuário
    ├── user-profile.md        # Perfil consolidado derivado do quiz
    └── job-listings.md        # Resultados da busca de vagas (NOVO)
```

## Tasks

### 1. Criar `personas/scout.md`

O Scout deve conter:

**Responsabilidade**: Buscar vagas de emprego em sites especializados com base no perfil do usuário. Utilizar Firecrawl como ferramenta primária e `fetch` como fallback.

**Skills**:
- `skills/job-search.md` — Lógica de busca e extração de vagas (DEVE ser carregada como parte do playbook).

**Ferramentas do Zed**:
- `terminal` — executar o Firecrawl via linha de comando
- `fetch` — ferramenta de acesso web nativa (fallback)
- `read_file` — ler o perfil do usuário em `data/user-profile.md`
- `write_file` — salvar resultados em `data/job-listings.md`

**Arquivos de Estado**:
- `data/user-profile.md` — perfil do usuário para personalizar a busca
- `data/job-listings.md` — resultados da busca de vagas

**Fontes de Vagas**:
1. InfoJobs (https://www.infojobs.com.br/)
2. Vagas.com (https://www.vagas.com.br/)
3. Indeed (https://www.indeed.com.br/)
4. Catho (https://www.catho.com.br/)
5. LinkedIn (https://www.linkedin.com/jobs/)

**Fluxo de Execução**:
1. Receber o perfil do usuário via envelope de despacho
2. Construir queries de busca baseadas no perfil (funções alvo, localização, preferências)
3. Tentar executar o Firecrawl via terminal para cada site
4. Se o Firecrawl falhar, usar a ferramenta `fetch` para acessar os sites
5. Extrair informações das vagas (título, empresa, localização, descrição, link)
6. Filtrar vagas com base nas preferências do usuário (remoto/híbrido/presencial, localização)
7. Salvar resultados em `data/job-listings.md`
8. Retornar envelope de resposta com os resultados

### 2. Criar `skills/job-search.md`

Protocolo de busca de vagas com:
- Construção de queries de busca
- Formato de comando Firecrawl
- Procedimento de fallback para `fetch`
- Formato de extração de dados
- Regras de filtragem

#### Construção de Queries

O agente deve construir queries de busca utilizando os seguintes campos do `data/user-profile.md`:
1. Funções alvo (usar a primeira função da lista)
2. Localização (se for "Remoto", usar "remoto"; caso contrário, usar a cidade/estado)
3. Preferências de trabalho (remoto, híbrido, presencial)

Exemplo de query: "Desenvolvedor Frontend remoto"

#### Formato de Comando Firecrawl

O Firecrawl deve ser executado via terminal com o seguinte formato:

```sh
firecrawl scrape --url "[URL_DO_SITE]" --formats markdown
```

O agente deve executar este comando para cada site de vagas, substituindo [URL_DO_SITE] pela URL de busca do site com a query incorporada.

Exemplos de URLs de busca:
1. InfoJobs: https://www.infojobs.com.br/vagas-de-emprego.aspx?palabra=[QUERY]
2. Vagas.com: https://www.vagas.com.br/vagas/[QUERY]
3. Indeed: https://www.indeed.com.br/jobs?q=[QUERY]
4. Catho: https://www.catho.com.br/vagas/[QUERY]
5. LinkedIn: https://www.linkedin.com/jobs/search/?keywords=[QUERY]

#### Procedimento de Fallback

1. Tentar executar o comando Firecrawl via `terminal`
2. Se o comando falhar (código de saída diferente de 0) ou retornar erro, usar a ferramenta `fetch` para acessar a URL
3. Se o `fetch` também falhar, registrar o erro no campo `erros` e continuar com o próximo site
4. Não interromper a execução se um site falhar; tentar todos os sites da lista

#### Formato de Extração de Dados

Para cada vaga encontrada, extrair os seguintes campos:
1. Título da vaga
2. Empresa
3. Localização
4. Tipo de trabalho (remoto, híbrido, presencial)
5. Descrição resumida (máximo 200 caracteres)
6. Link para a vaga

#### Regras de Filtragem

1. Filtrar vagas com base na preferência de trabalho do usuário:
   - Se preferência for "Remoto", mostrar apenas vagas remotas
   - Se preferência for "Híbrido", mostrar vagas híbridas e remotas
   - Se preferência for "Presencial", mostrar vagas presenciais e híbridas
2. Filtrar vagas com base na localização (se não for remoto):
   - Se a localização do usuário for "Remoto", mostrar todas as vagas
   - Caso contrário, mostrar vagas que contenham a cidade/estado do usuário na localização
3. Limitar resultados a no máximo 10 vagas por site

### 3. Atualizar `skills/dispatch.md`

Adicionar a especificação de handoff para o Scout:

#### Especificação de Handoff para o Scout

**Gatilho**: Usuário seleciona a opção A (Buscar vagas) no menu do Maestro.

**Envelope de Despacho (Maestro constrói este prompt para `spawn_agent`)**:

```
## DESPACHO: SCOUT
### referencia_persona
[Conteúdo completo de personas/scout.md]

### tarefa
Buscar vagas de emprego com base no perfil do usuário.

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
Nenhum contexto adicional necessário.

### saida_esperada
Resultados da busca de vagas em formato de lista numerada com pares chave-valor.
```

**Processamento**: O Scout executa a skill `skills/job-search.md` para buscar vagas.

**Envelope de Resposta (Scout retorna isto)**:

```
## RESPOSTA: SCOUT
### estado
[sucesso | erro]

### resumo
[Resumo legível de 2-3 frases para o usuário, informando quantas vagas foram encontradas e em quais sites]

### dados
[Resultados como listas numeradas com pares chave-valor. Cada vaga deve ter: Título, Empresa, Localização, Tipo, Descrição, Link. Sem tabelas markdown.]

### erros
[Apenas se estado for erro: o que deu errado. Se parcialmente bem-sucedido, listar quais sites falharam.]
```

### 4. Criar template `data/job-listings.md`

Template para armazenar os resultados da busca de vagas:

```
Vagas encontradas em: [DATA_HORA]

Perfil do usuário:
  Nome: [valor]
  Funções alvo: [lista separada por vírgulas]
  Localização: [valor]
  Preferências de trabalho: [valor]

Resultados:
  1. Título: [valor]
     Empresa: [valor]
     Localização: [valor]
     Tipo: [valor]
     Descrição: [valor]
     Link: [valor]
  2. Título: [valor]
     Empresa: [valor]
     Localização: [valor]
     Tipo: [valor]
     Descrição: [valor]
     Link: [valor]
  ...

Sites consultados:
  - InfoJobs: [sucesso | erro: motivo]
  - Vagas.com: [sucesso | erro: motivo]
  - Indeed: [sucesso | erro: motivo]
  - Catho: [sucesso | erro: motivo]
  - LinkedIn: [sucesso | erro: motivo]
```

## Esquemas dos Arquivos de Dados

### data/job-listings.md

Gerado pelo Scout a partir da busca de vagas. Contém os resultados estruturados da busca.

## Fluxo

```
1. Maestro recebe seleção "A" do usuário
        │
        ▼
2. Maestro constrói envelope de despacho para o Scout
        │
        ▼
3. Maestro despacha o Scout via spawn_agent
        │
        ▼
4. Scout lê o perfil do usuário (data/user-profile.md)
        │
        ▼
5. Scout constrói queries de busca
        │
        ▼
6. Scout tenta executar Firecrawl via terminal para cada site
        │
        ├─ Sucesso → extrair dados das vagas
        ├─ Falha → usar fetch como fallback
        └─ Fallback falha → registrar erro e continuar
        │
        ▼
7. Scout filtra vagas com base no perfil do usuário
        │
        ▼
8. Scout salva resultados em data/job-listings.md
        │
        ▼
9. Scout retorna envelope de resposta ao Maestro
        │
        ▼
10. Maestro exibe resultados ao usuário
        │
        ▼
11. Maestro apresenta o menu novamente
```

## Notas Técnicas

- **Firecrawl**: Ferramenta de linha de comando para extração de dados web. Deve ser executada via `terminal`.
- **Fallback**: Se o Firecrawl falhar, o agente deve usar a ferramenta `fetch` nativa do Zed.
- **Orquestração**: O Scout é despachado pelo Maestro usando `spawn_agent`.
- **Armazenamento de estado**: Resultados são salvos em arquivos Markdown sob `data/`.
- **Simplicidade**: Sem cache, sem IDs de sessão. O Scout faz a busca e retorna resultados diretamente.

## Testes

- Agente recebe perfil do usuário e constrói queries de busca corretas
- Agente tenta executar o Firecrawl via terminal
- Se o Firecrawl falhar, o agente usa o `fetch` como fallback
- Agente extrai informações das vagas corretamente
- Agente filtra vagas com base nas preferências do usuário
- Agente salva resultados em `data/job-listings.md`
- Agente retorna envelope de resposta no formato correto
- Maestro exibe resultados ao usuário

## Entregável

Scout totalmente funcional com busca de vagas via Firecrawl e fallback para `fetch`.
