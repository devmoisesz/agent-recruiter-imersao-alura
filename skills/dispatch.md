## Protocolo de Despacho e Handoff de Agentes

### 1. Tabela de Roteamento
- **Scout** – Busca de vagas de emprego (agente futuro)
- **Curator** – Busca de cursos e conteúdos de aprendizado (agente implementado)
- **Coach** – Simulação de entrevistas (agente futuro)
- **Maestro** – Orquestrador principal, lida com o quiz e o menu

### 2. Envelope de Despacho (Construído pelo Maestro)
```
## DESPACHO: [NOME_DO_AGENTE]
### referencia_persona
[Conteúdo completo de personas/<nome_do_agente_minusculo>.md]

### tarefa
[Uma frase descrevendo o que o agente deve fazer]

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
[Contexto específico: ex: qual vaga para entrevistar, quais habilidades buscar cursos]

### saida_esperada
[Exatamente em que formato o agente deve retornar]
```

### 3. Envelope de Resposta (Retornado pelo agente despachado)
```
## RESPOSTA: [NOME_DO_AGENTE]
### estado
[sucesso | erro]

### resumo
[Resumo legível de 2-3 frases para o usuário]

### dados
[Resultados como listas numeradas com pares chave-valor. Sem tabelas markdown.]

### erros
[Apenas se estado for erro: o que deu errado]
```

### 4. Especificações de Handoff por Agente
- **Scout**: 
  - **Gatilho**: Usuário seleciona a opção A (Buscar vagas) no menu do Maestro.
  - **Envelope de Despacho**:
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
  - **Processamento**: O Scout executa a skill `skills/job-search.md` para buscar vagas.
  - **Envelope de Resposta**:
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
- **Curator**: 
  - **Gatilho**: Usuário seleciona a opção B (Encontrar cursos) no menu do Maestro.
  - **Envelope de Despacho**:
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
  - **Processamento**: O Curator executa a skill `skills/course-search.md` para buscar cursos.
  - **Envelope de Resposta**:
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
- **Coach**: Recebe `perfil_usuario` e `contexto` com tipo de entrevista; devolve roteiro de entrevista e feedback (agente futuro).

### 5. Despacho Sequencial do Coach (6 despachos)
1. Coleta de informações da entrevista
2. Geração de perguntas
3. Simulação de respostas do usuário
4. Avaliação de respostas
5. Feedback detalhado
6. Plano de melhoria

### 6. Regras de Tratamento de Erros
- Se o agente retornar `estado: erro`, o Maestro deve incluir o campo `erros` na resposta ao usuário.
- O Maestro nunca deve continuar silenciosamente; deve relatar o erro e oferecer opções de retry ou abort.
- Em caso de falha de busca web dentro de `skills/course-analysis.md` (não implementado ainda), o agente deve tentar fallback; se falhar novamente, pular a habilidade e continuar.
