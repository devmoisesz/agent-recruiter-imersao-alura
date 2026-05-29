# Curator — Buscador de Cursos

## Visão Geral

Agente especializado na busca e recomendação de cursos que complementam as habilidades faltantes do usuário em relação às vagas encontradas. O Curator utiliza a ferramenta de linha de comando **Firecrawl** para extrair dados de sites de cursos e, em caso de falha, recorre à ferramenta de acesso web nativa do Zed (`fetch`). O agente cruza o perfil do usuário, as vagas encontradas e identifica lacunas de habilidades para buscar cursos personalizados.

**Objetivo**: Criar o Curator — agente que busca cursos complementares com base nas habilidades faltantes do usuário em relação às vagas, utilizando Firecrawl como ferramenta primária e `fetch` como fallback.

## Diretrizes para Modelos MoE

Todas as personas e skills são projetadas para modelos Mixture of Experts (MoE). Siga estas regras:

- Sem instruções ambíguas. Cada passo deve especificar exatamente o que fazer, qual ferramenta usar e qual formato de saída produzir.
- Sem tabelas markdown em nenhuma saída. Use listas numeradas com pares chave-valor para dados estruturados.
- Todos os caminhos de arquivo devem ser relativos à raiz do projeto com prefixo explícito `data/`. A raiz do projeto é o diretório `agent-recruiter/`.
- Se uma ferramenta falhar, o agente deve relatar a falha no campo `erros` e não continuar silenciosamente.
- Nunca invente dados. Se uma busca web falhar, reporte o erro exato e pare. **Exceção**: Se a busca falhar para uma habilidade específica, tente o fallback; se o fallback também falhar, pule essa habilidade e continue com as restantes.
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
└──────┬─────────────┬──────────────┬─────────────┘
       │             │              │
       ▼             ▼              ▼
┌─────────┐   ┌──────────┐   ┌──────────────┐
│ SCOUT   │   │ CURATOR  │   │ COACH        │
│ (Busca  │   │ (Busca   │   │ (Simulação   │
│  de     │   │  de      │   │  de          │
│  Vagas) │   │  Cursos) │   │  Entrevistas)│
└─────────┘   └──────────┘   └──────────────┘
```

**Escopo**: Apenas o bloco Curator. O Maestro e o Scout já foram construídos nas fases anteriores. O Coach será construído na fase seguinte.

## Estrutura de Diretórios

```
agent-recruiter/
├── AGENTS.md                   # Instruções de inicialização para o agente
├── personas/
│   ├── maestro.md             # Orquestrador principal
│   ├── scout.md               # Agente buscador de vagas
│   └── curator.md             # Agente buscador de cursos (NOVO)
├── skills/
│   ├── dispatch.md            # Despacho de agentes e protocolo de handoff
│   ├── job-search.md          # Skill de busca de vagas
│   └── course-search.md       # Skill de busca de cursos (NOVO)
└── data/
    ├── personality-quiz.md    # Quiz de personalidade do usuário
    ├── user-profile.md        # Perfil consolidado derivado do quiz
    ├── job-listings.md        # Resultados da busca de vagas
    └── course-recommendations.md  # Recomendações de cursos (NOVO)
```

## Tasks

### 1. Criar `personas/curator.md`

O Curator deve conter:

**Responsabilidade**: Buscar cursos em sites especializados que complementem as habilidades faltantes do usuário em relação às vagas encontradas. Utilizar Firecrawl como ferramenta primária e `fetch` como fallback.

**Skills**:
- `skills/course-search.md` — Lógica de busca e extração de cursos (DEVE ser carregada como parte do playbook).

**Ferramentas do Zed**:
- `terminal` — executar o Firecrawl via linha de comando
- `fetch` — ferramenta de acesso web nativa (fallback)
- `read_file` — ler o perfil do usuário em `data/user-profile.md` e as vagas em `data/job-listings.md`
- `write_file` — salvar resultados em `data/course-recommendations.md`

**Arquivos de Estado**:
- `data/user-profile.md` — perfil do usuário para identificar habilidades atuais
- `data/job-listings.md` — vagas encontradas para identificar habilidades exigidas
- `data/course-recommendations.md` — recomendações de cursos

**Fontes de Cursos**:
1. Alura (https://www.alura.com.br/)
2. Rocketseat (https://www.rocketseat.com.br/)
3. Udemy (https://www.udemy.com/)
4. FreeCodeCamp (https://www.freecodecamp.org/)

**Fluxo de Execução**:
1. Receber o perfil do usuário e contexto via envelope de despacho
2. Ler `data/user-profile.md` para identificar habilidades atuais do usuário
3. Ler `data/job-listings.md` para identificar habilidades exigidas nas vagas
4. Cruzar dados para identificar habilidades faltantes
5. Construir queries de busca para cada habilidade faltante
6. Tentar executar o Firecrawl via terminal para cada site e habilidade
7. Se o Firecrawl falhar, usar a ferramenta `fetch` para acessar os sites
8. Extrair informações dos cursos (título, plataforma, descrição, link, carga horária)
9. Filtrar e priorizar cursos relevantes para as habilidades faltantes
10. Salvar resultados em `data/course-recommendations.md`
11. Retornar envelope de resposta com os resultados

### 2. Criar `skills/course-search.md`

Protocolo de busca de cursos com:
- Identificação de habilidades faltantes
- Construção de queries de busca
- Formato de comando Firecrawl
- Procedimento de fallback para `fetch`
- Formato de extração de dados
- Regras de filtragem e priorização

#### Identificação de Habilidades Faltantes

1. Ler `data/user-profile.md` e extrair o campo `Habilidades atuais`
2. Ler `data/job-listings.md` e analisar as descrições das vagas para identificar habilidades exigidas
3. Cruzar as listas: habilidades exigidas nas vagas que NÃO estão nas habilidades atuais do usuário
4. Priorizar no máximo 5 habilidades faltantes mais mencionadas nas vagas

#### Construção de Queries

O agente deve construir queries de busca utilizando as habilidades faltantes identificadas.

Exemplo de query: "Curso de Python", "Curso de React", "Curso de SQL"

#### Formato de Comando Firecrawl

O Firecrawl deve ser executado via terminal com o seguinte formato:

```sh
firecrawl scrape --url "[URL_DO_SITE]" --formats markdown
```

O agente deve executar este comando para cada site de cursos, substituindo [URL_DO_SITE] pela URL de busca do site com a query incorporada.

Exemplos de URLs de busca:
1. Alura: https://www.alura.com.br/busca?query=[QUERY]
2. Rocketseat: https://www.rocketseat.com.br/discover?search=[QUERY]
3. Udemy: https://www.udemy.com/courses/search/?q=[QUERY]
4. FreeCodeCamp: https://www.freecodecamp.org/learn (acessar diretamente e buscar por [QUERY] no conteúdo)

#### Procedimento de Fallback

1. Tentar executar o comando Firecrawl via `terminal`
2. Se o comando falhar (código de saída diferente de 0) ou retornar erro, usar a ferramenta `fetch` para acessar a URL
3. Se o `fetch` também falhar, registrar o erro no campo `erros` e continuar com o próximo site/habilidade
4. Não interromper a execução se um site falhar; tentar todos os sites da lista para cada habilidade

#### Formato de Extração de Dados

Para cada curso encontrado, extrair os seguintes campos:
1. Título do curso
2. Plataforma (Alura, Rocketseat, Udemy, FreeCodeCamp)
3. Habilidade relacionada
4. Descrição resumida (máximo 200 caracteres)
5. Carga horária ou duração (se disponível)
6. Link para o curso
7. Gratuito ou Pago (se identificável)

#### Regras de Filtragem e Priorização

1. Priorizar cursos que correspondam diretamente às habilidades faltantes identificadas
2. Limitar resultados a no máximo 3 cursos por habilidade faltante
3. Limitar total de cursos a 15 resultados
4. Se houver cursos gratuitos e pagos para a mesma habilidade, priorizar gratuitos
5. Incluir variedade de plataformas quando possível

### 3. Atualizar `skills/dispatch.md`

Adicionar a especificação de handoff para o Curator:

#### Especificação de Handoff para o Curator

**Gatilho**: Usuário seleciona a opção B (Encontrar cursos) no menu do Maestro.

**Envelope de Despacho (Maestro constrói este prompt para `spawn_agent`)**:

```
## DESPACHO: CURATOR
### referencia_persona
[Conteúdo completo de personas/curator.md]

### tarefa
Buscar cursos que complementem as habilidades faltantes do usuário em relação às vagas encontradas.

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
Vagas encontradas disponíveis em data/job-listings.md. Identificar habilidades faltantes e buscar cursos correspondentes.

### saida_esperada
Recomendações de cursos em formato de lista numerada com pares chave-valor, organizados por habilidade faltante.
```

**Processamento**: O Curator executa a skill `skills/course-search.md` para buscar cursos.

**Envelope de Resposta (Curator retorna isto)**:

```
## RESPOSTA: CURATOR
### estado
[sucesso | erro]

### resumo
[Resumo legível de 2-3 frases para o usuário, informando quantos cursos foram encontrados e para quais habilidades faltantes]

### dados
[Resultados como listas numeradas com pares chave-valor. Cada curso deve ter: Título, Plataforma, Habilidade, Descrição, Duração, Link, Tipo. Sem tabelas markdown.]

### erros
[Apenas se estado for erro: o que deu errado. Se parcialmente bem-sucedido, listar quais sites falharam.]
```

### 4. Criar template `data/course-recommendations.md`

Template para armazenar as recomendações de cursos:

```
Recomendações de cursos geradas em: [DATA_HORA]

Perfil do usuário:
  Nome: [valor]
  Habilidades atuais: [lista separada por vírgulas]
  Funções alvo: [lista separada por vírgulas]

Habilidades faltantes identificadas:
  1. [habilidade 1]
  2. [habilidade 2]
  3. [habilidade 3]
  ...

Recomendações por habilidade:

Habilidade: [habilidade 1]
  1. Título: [valor]
     Plataforma: [valor]
     Descrição: [valor]
     Duração: [valor]
     Link: [valor]
     Tipo: [Gratuito | Pago]
  2. Título: [valor]
     Plataforma: [valor]
     Descrição: [valor]
     Duração: [valor]
     Link: [valor]
     Tipo: [Gratuito | Pago]

Habilidade: [habilidade 2]
  1. Título: [valor]
     Plataforma: [valor]
     Descrição: [valor]
     Duração: [valor]
     Link: [valor]
     Tipo: [Gratuito | Pago]
  ...

Sites consultados:
  - Alura: [sucesso | erro: motivo]
  - Rocketseat: [sucesso | erro: motivo]
  - Udemy: [sucesso | erro: motivo]
  - FreeCodeCamp: [sucesso | erro: motivo]
```

## Esquemas dos Arquivos de Dados

### data/course-recommendations.md

Gerado pelo Curator a partir da busca de cursos. Contém as recomendações estruturadas organizadas por habilidade faltante.

## Fluxo

```
1. Maestro recebe seleção "B" do usuário
        │
        ▼
2. Maestro verifica se data/job-listings.md existe
        │
        ├─ Existe → continuar
        └─ Não existe → informar usuário para buscar vagas primeiro (opção A)
        │
        ▼
3. Maestro constrói envelope de despacho para o Curator
        │
        ▼
4. Maestro despacha o Curator via spawn_agent
        │
        ▼
5. Curator lê o perfil do usuário (data/user-profile.md)
        │
        ▼
6. Curator lê as vagas encontradas (data/job-listings.md)
        │
        ▼
7. Curator identifica habilidades faltantes
        │
        ▼
8. Curator constrói queries de busca para cada habilidade
        │
        ▼
9. Curator tenta executar Firecrawl via terminal para cada site
        │
        ├─ Sucesso → extrair dados dos cursos
        ├─ Falha → usar fetch como fallback
        └─ Fallback falha → registrar erro e continuar
        │
        ▼
10. Curator filtra e prioriza cursos relevantes
        │
        ▼
11. Curator salva resultados em data/course-recommendations.md
        │
        ▼
12. Curator retorna envelope de resposta ao Maestro
        │
        ▼
13. Maestro exibe recomendações ao usuário
        │
        ▼
14. Maestro apresenta o menu novamente
```

## Notas Técnicas

- **Firecrawl**: Ferramenta de linha de comando para extração de dados web. Deve ser executada via `terminal`.
- **Fallback**: Se o Firecrawl falhar, o agente deve usar a ferramenta `fetch` nativa do Zed.
- **Orquestração**: O Curator é despachado pelo Maestro usando `spawn_agent`.
- **Armazenamento de estado**: Resultados são salvos em arquivos Markdown sob `data/`.
- **Identificação de habilidades**: O agente deve analisar as descrições das vagas para identificar tecnologias e habilidades exigidas.
- **Simplicidade**: Sem cache, sem IDs de sessão. O Curator faz a busca e retorna resultados diretamente.

## Testes

- Agente recebe perfil do usuário e vagas encontradas
- Agente identifica corretamente habilidades faltantes
- Agente constrói queries de busca corretas para cada habilidade
- Agente tenta executar o Firecrawl via terminal
- Se o Firecrawl falhar, o agente usa o `fetch` como fallback
- Agente extrai informações dos cursos corretamente
- Agente filtra e prioriza cursos relevantes
- Agente salva resultados em `data/course-recommendations.md`
- Agente retorna envelope de resposta no formato correto
- Maestro exibe recomendações ao usuário
- Maestro informa usuário para buscar vagas primeiro se data/job-listings.md não existir

## Entregável

Curator totalmente funcional com busca de cursos via Firecrawl e fallback para `fetch`, identificando habilidades faltantes em relação às vagas encontradas.
