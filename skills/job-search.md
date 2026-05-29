# Skill – Busca de Vagas (Job Search)

## Visão Geral
Este documento define a lógica de busca, extração e filtragem de vagas de emprego para o Scout. O agente deve seguir rigorosamente os passos abaixo.

## 1. Construção de Queries
O agente deve construir queries de busca utilizando os seguintes campos do `data/user-profile.md`:
1. **Funções alvo**: usar a primeira função da lista (campo `Funções alvo`).
2. **Localização**: se for "Remoto", usar "remoto"; caso contrário, usar a cidade/estado do campo `Localização`.
3. **Preferências de trabalho**: remoto, híbrido ou presencial (campo `Preferências de trabalho`).

**Exemplo de query**: "Desenvolvedor Frontend remoto"

## 2. Formato de Comando Firecrawl
O Firecrawl deve ser executado via `terminal` com o seguinte formato:
```sh
firecrawl scrape --url "[URL_DO_SITE]" --formats markdown
```

### URLs de Busca por Site:
1. **InfoJobs**: https://www.infojobs.com.br/vagas-de-emprego.aspx?palabra=[QUERY]
2. **Vagas.com**: https://www.vagas.com.br/vagas/[QUERY]
3. **Indeed**: https://www.indeed.com.br/jobs?q=[QUERY]
4. **Catho**: https://www.catho.com.br/vagas/[QUERY]
5. **LinkedIn**: https://www.linkedin.com/jobs/search/?keywords=[QUERY]

**Substitua [QUERY] pela query construída no passo 1, com espaços substituídos por sinais de adição (+) ou codificação URL adequada.**

## 3. Procedimento de Fallback
1. Tentar executar o comando Firecrawl via `terminal`.
2. Se o comando falhar (código de saída diferente de 0) ou retornar erro, usar a ferramenta `fetch` para acessar a URL diretamente.
3. Se o `fetch` também falhar, registrar o erro no campo `erros` e continuar com o próximo site.
4. Não interromper a execução se um site falhar; tentar todos os sites da lista.

## 4. Formato de Extração de Dados
Para cada vaga encontrada, extrair os seguintes campos:
1. **Título da vaga**
2. **Empresa**
3. **Localização**
4. **Tipo de trabalho** (remoto, híbrido, presencial)
5. **Descrição resumida** (máximo 200 caracteres)
6. **Link para a vaga**

## 5. Regras de Filtragem
1. Filtrar vagas com base na preferência de trabalho do usuário:
   - Se preferência for "Remoto", mostrar apenas vagas remotas.
   - Se preferência for "Híbrido", mostrar vagas híbridas e remotas.
   - Se preferência for "Presencial", mostrar vagas presenciais e híbridas.
2. Filtrar vagas com base na localização (se não for remoto):
   - Se a localização do usuário for "Remoto", mostrar todas as vagas.
   - Caso contrário, mostrar vagas que contenham a cidade/estado do usuário na localização.
3. Limitar resultados a no máximo 10 vagas por site.

## 6. Formato de Saída
Os resultados devem ser salvos em `data/job-listings.md` seguindo o template definido e retornados no envelope de resposta usando listas numeradas com pares chave-valor (sem tabelas markdown).

## 7. Tratamento de Erros
- Se uma ferramenta falhar, relatar a falha no campo `erros` e não continuar silenciosamente.
- Nunca invente dados. Se uma busca web falhar, reporte o erro exato e pare (ou continue com os próximos sites, se aplicável).
- Se parcialmente bem-sucedido (alguns sites falharam), listar quais sites falharam no campo `erros`.
