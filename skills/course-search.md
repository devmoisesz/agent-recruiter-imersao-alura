# Skill – Busca de Cursos (Course Search)

## Visão Geral
Este documento define o protocolo de busca e extração de cursos para o agente Curator. O agente deve seguir exatamente estes passos para identificar habilidades faltantes e buscar cursos correspondentes.

## 1. Identificação de Habilidades Faltantes

1. Ler `data/user-profile.md` e extrair o campo `Habilidades atuais`
2. Ler `data/job-listings.md` e analisar as descrições das vagas para identificar habilidades exigidas
3. Cruzar as listas: habilidades exigidas nas vagas que NÃO estão nas habilidades atuais do usuário
4. Priorizar no máximo 5 habilidades faltantes mais mencionadas nas vagas

## 2. Construção de Queries

O agente deve construir queries de busca utilizando as habilidades faltantes identificadas.

Exemplo de query: "Curso de Python", "Curso de React", "Curso de SQL"

## 3. Formato de Comando Firecrawl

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

## 4. Procedimento de Fallback

1. Tentar executar o comando Firecrawl via `terminal`
2. Se o comando falhar (código de saída diferente de 0) ou retornar erro, usar a ferramenta `fetch` para acessar a URL
3. Se o `fetch` também falhar, registrar o erro no campo `erros` e continuar com o próximo site/habilidade
4. Não interromper a execução se um site falhar; tentar todos os sites da lista para cada habilidade

## 5. Formato de Extração de Dados

Para cada curso encontrado, extrair os seguintes campos:
1. Título do curso
2. Plataforma (Alura, Rocketseat, Udemy, FreeCodeCamp)
3. Habilidade relacionada
4. Descrição resumida (máximo 200 caracteres)
5. Carga horária ou duração (se disponível)
6. Link para o curso
7. Gratuito ou Pago (se identificável)

## 6. Regras de Filtragem e Priorização

1. Priorizar cursos que correspondam diretamente às habilidades faltantes identificadas
2. Limitar resultados a no máximo 3 cursos por habilidade faltante
3. Limitar total de cursos a 15 resultados
4. Se houver cursos gratuitos e pagos para a mesma habilidade, priorizar gratuitos
5. Incluir variedade de plataformas quando possível

## 7. Formato de Saída

Os resultados devem ser salvos em `data/course-recommendations.md` seguindo o template especificado, e retornados no envelope de resposta usando listas numeradas com pares chave-valor (sem tabelas markdown).
