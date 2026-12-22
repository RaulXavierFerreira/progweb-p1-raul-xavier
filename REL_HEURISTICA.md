# Relatório de Avaliação Heurística — Sistema de Academia

**Avaliador:** Raul Xavier Ferreira  
**Projeto:** progweb-p1-raul-xavier  

---

## Problema 1
- Onde: formulário de edição de cadastro
- O que observei: ao editar um registro e salvar, o sistema exibe mensagem confirmando que atualizou, mas os dados não são alterados na tela nem no banco (feedback falso)
- Heurística violada: 1 (visibilidade do status do sistema)
- Gravidade: 4
- Correção proposta: garantir que a requisição de atualização (`PUT`/`PATCH`) persista no backend e só exibir a mensagem de sucesso após a resposta positiva (`200 OK`) e atualização da lista na tela
- Evidência: ![Falso aviso de atualização](docs/s6/01-edicao-nao-salva.png)

## Problema 2
- Onde: formulário de cadastro de alunos
- O que observei: ao tentar salvar um aluno preenchido, o sistema bloqueia o cadastro exibindo mensagem de que nome e CPF estão vazios
- Heurística violada: 9 (reconhecer, diagnosticar e sair do erro)
- Gravidade: 4
- Correção proposta: corrigir a leitura dos campos do formulário no envio para a API e validar cada campo individualmente com mensagens claras apontando o erro real
- Evidência: ![Erro ao salvar aluno](docs/s6/02-erro-salvar-aluno.png)

## Problema 3
- Onde: formulário de cadastro de matrícula
- O que observei: ao tentar cadastrar um aluno na matrícula, a tela exibe o erro técnico cru `"Cannot destructure property 'alunoId' of 'undefined' as it is undefined"` e impede o salvamento
- Heurística violada: 9 (reconhecer, diagnosticar e sair do erro) e 2 (correspondência com o mundo real)
- Gravidade: 4
- Correção proposta: enviar o cabeçalho `Content-Type: application/json` e o `body` corretamente no `fetch`, validar o `req.body` no backend e retornar mensagens amigáveis em português em vez de erros internos de JavaScript
- Evidência: ![Erro técnico no cadastro de matrícula](docs/s6/05-erro-cadastro-matricula.png)

## Problema 4
- Onde: listagem de alunos/clientes
- O que observei: a tela exibe a lista de cadastrados, mas não possui campo de busca ou filtro para localizar um registro rapidamente
- Heurística violada: 7 (flexibilidade e eficiência de uso)
- Gravidade: 2
- Correção proposta: adicionar um campo de busca por nome ou CPF acima da tabela para filtrar os registros em tempo real
- Evidência: ![Lista sem campo de busca](docs/s6/03-lista-sem-busca.png)

## Problema 5 (Acessibilidade)
- Onde: formulários de cadastro e edição
- O que observei: campos dependem apenas de `placeholder` (ou não possuem `<label>` associado via `for`/`id`), dificultando a leitura por leitores de tela e fazendo o usuário perder a referência do campo ao digitar *(ajuste se o seu achado de acessibilidade foi contraste ou idioma)*
- Heurística violada: 6 (reconhecimento em vez de memorização) — Acessibilidade
- Gravidade: 3
- Correção proposta: adicionar `<label for="...">` visível e associado ao `id` de cada `<input>` e `<select>`
- Evidência: ![Falta de label nos campos]

## Problema 6 (Acessibilidade)
- Onde: navegação geral da página pelo teclado
- O que observei: ao navegar usando apenas `Tab`, o indicador de foco fica pouco visível ou se perde em botões de ação *(ajuste conforme o resultado do seu teste de teclado)*
- Heurística violada: 7 (flexibilidade e eficiência de uso) — Acessibilidade
- Gravidade: 3
- Correção proposta: manter elementos interativos como `<button>`/`<input>` nativos e estilizar `:focus-visible` com contorno claro e alto contraste
- Evidência: ![Foco no teclado]

## Problema 7 (SPA)
- Onde: mensagens de feedback e ações assíncronas (salvar/excluir)
- O que observei: não existe região `aria-live` para anunciar dinamicamente mensagens de sucesso/erro, e o botão de salvar não indica estado de carregamento enquanto aguarda a API
- Heurística violada: 1 (visibilidade do status do sistema) — Requisito de SPA
- Gravidade: 3
- Correção proposta: adicionar um container de mensagens com `role="status"` / `aria-live="polite"`, desabilitar o botão com texto `"Salvando..."` durante o `fetch` e mover o foco para um ponto lógico após exclusões
- Evidência: ![Ausência de aria-live e estado de carregamento]

---

## Resumo — 3 problemas prioritários para resolver no Projeto 2

1. **Problema 3 (Gravidade 4 — Cadastro de matrícula):** corrigir o envio do JSON/tratamento do `req.body` e substituir erros técnicos crus por mensagens claras em português.
2. **Problema 1 (Gravidade 4 — Edição sem persistência):** corrigir a atualização real dos dados no backend/frontend para eliminar o feedback falso de "atualizado".
3. **Problema 8 (Gravidade 3 — Feedback e acessibilidade SPA):** implementar `aria-live="polite"`, estado de carregamento nos botões durante requisições e gerenciamento de foco após ações.