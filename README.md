# 🎼 Maestro — Orquestrador de Carreira Tech

> Projeto desenvolvido durante a **Imersão IA da Alura**, explorando arquiteturas multi-agente com LLMs para acelerar a jornada de quem busca uma oportunidade na área de tecnologia.

---

## Sobre a Imersão IA da Alura

A Imersão IA é um evento gratuito promovido pela Alura em parceria com o Google, voltado para quem quer aprender na prática como construir aplicações com Inteligência Artificial. Ao longo das aulas, os participantes exploram desde os fundamentos de prompts até a criação de sistemas mais sofisticados, com foco em casos de uso reais e aplicáveis no dia a dia.

Este repositório é um dos projetos nascidos desse aprendizado — um sistema multi-agente que combina orquestração de LLMs, busca de dados em tempo real e geração de conteúdo personalizado.

---

## O Projeto

O **Maestro** é um assistente conversacional de desenvolvimento de carreira. Ele conduz o usuário por um quiz inicial para entender seu perfil — área de interesse, nível de experiência, localização e habilidades técnicas — e a partir daí orquestra um conjunto de subagentes especializados, cada um com uma responsabilidade bem definida.

### Subagentes

**Scout**
Responsável por buscar vagas de emprego em sites como LinkedIn, Indeed, Catho e outros. Utiliza o Firecrawl para extração de dados e filtra os resultados com base no perfil do usuário — área, nível e preferência de modelo de trabalho (remoto, híbrido ou presencial).

**Curator**
Analisa as vagas encontradas pelo Scout, identifica as lacunas entre as habilidades atuais do usuário e as exigidas pelo mercado, e recomenda cursos da Alura, Udemy, Rocketseat e FreeCodeCamp para preencher essas lacunas. Prioriza opções gratuitas quando disponíveis.

**Coach**
Conduz uma simulação de entrevista técnica baseada em uma vaga selecionada pelo usuário. Faz cinco perguntas — misturando comportamentais e técnicas, calibradas pelo nível de experiência — dá feedback após cada resposta e encerra com uma pontuação geral e sugestões de melhoria.

---

## Arquitetura

```
Usuário
   │
   ▼
Maestro (Orquestrador)
   ├── Scout   → busca vagas tech via Firecrawl
   ├── Curator → recomenda cursos para habilidades faltantes
   └── Coach   → simula entrevistas com base nas vagas encontradas
```

Todo o estado da aplicação é armazenado em arquivos Markdown dentro de `data/`, tornando o fluxo auditável e fácil de inspecionar.

---

## Estrutura do Repositório

```
.
├── AGENTS.md                     # Ponto de entrada e instruções para o agente
├── personas/
│   ├── maestro.md                # Orquestrador principal
│   ├── scout.md                  # Agente de busca de vagas
│   ├── curator.md                # Agente de recomendação de cursos
│   └── coach.md                  # Agente de simulação de entrevistas
├── skills/
│   ├── dispatch.md               # Protocolo de despacho entre agentes
│   ├── job-search.md             # Lógica de busca de vagas
│   ├── course-search.md          # Lógica de busca de cursos
│   └── interview-sim.md          # Lógica de simulação de entrevistas
└── data/
    ├── personality-quiz.md       # Respostas do quiz do usuário
    ├── user-profile.md           # Perfil consolidado
    ├── job-listings.md           # Vagas encontradas
    ├── course-recommendations.md # Cursos recomendados
    └── interview-session.md      # Histórico da entrevista simulada
```

---

*Feito com curiosidade, café e muito contexto de janela.*
