# 📊 Relatório de Testes e Resolução de Erros: WWIT API

Este documento detalha os planos de testes, os resultados esperados, os erros encontrados e as soluções implementadas durante as duas primeiras fases de desenvolvimento da API.

---

## Fase 1: Testes com Banco em Memória (`fake_db`)

### 1. Teste de Inserção (`POST /admin/obras`)

- **Retorno de sucesso:**
  ```json
  {"mensagem": "Obra adicionada com sucesso!", "obra": {"id": 1, "titulo": "Interestelar"}}
  ```
- **Erro mapeado:** tentativa de cadastrar uma segunda obra com um `id` já existente.
- **Solução implementada:** laço `for` verificando IDs pré-existentes. Caso encontrado, a API dispara um erro customizado: `HTTPException(status_code=400, detail="O id X já está em uso...")`.

### 2. Teste de Busca e Listagem (`GET`)

- **Retorno de sucesso:** uma lista de dicionários JSON contendo as obras ativas (na área pública) ou todas as obras (na área admin).
- **Erro mapeado:** ao buscar um ID inexistente ou um termo sem resultados, a API retornava um valor nulo (`null`) genérico.
- **Solução implementada:** verificações lógicas (`if not results:` ou o bloco `else` no laço `for`) para capturar respostas vazias e disparar `HTTPException(status_code=404, detail="Nenhum resultado encontrado...")`.

### 3. Teste de Atualização e Soft Delete (`PUT`)

- **Retorno de sucesso (status):**
  ```json
  {"mensagem": "Status da obra com id 1 atualizado para False."}
  ```
- **Erro mapeado:** atualizar uma obra exigia o envio de todos os campos no JSON, o que era ineficiente para edições parciais.
- **Solução implementada:** criação do schema `ObraUpdate` com todos os campos definidos como `Optional`. No `main.py`, foram adicionadas verificações `is not None` para atualizar apenas os campos enviados na requisição.

---

## Fase 2: Testes de Regressão com SQLite (ORM)

### 1. Teste de Autoincremento (`POST /admin/obras`)

- **Retorno de sucesso:** cadastro realizado sem a necessidade de enviar o campo `id` no payload JSON. O banco gerou automaticamente:
  ```json
  {"mensagem": "Obra adicionada com sucesso!", "obra": {"id": 1, "titulo": "Interestelar"}}
  ```
- **Solução estrutural:** o campo `id` foi reconfigurado como `Optional[int] = None` no `schemas.py`, e a coluna no banco (`models.py`) recebeu o atributo `primary_key=True`, transferindo a responsabilidade da geração de IDs para o SQLite.

### 2. Teste de Listagem e Atualização Parcial (`GET /obras` e `PUT /admin/obras/{id}`)

- **Erro encontrado:** a saída JSON retornou com os campos fora da sequência programada no `schemas.py`. O SQLAlchemy devolveu os dados na ordem nativa de processamento do banco, contornando a estrutura do Pydantic.
- **Solução implementada:**
  - Adição de `model_config = ConfigDict(from_attributes=True)` no `schemas.py`, para compatibilidade com o SQLAlchemy;
  - Inserção de `response_model=list[Obra]` e `response_model=list[ObraSearch]` nos decoradores das rotas `GET`;
  - Aplicação do conversor explícito `Obra.model_validate(obra_db)` no retorno da rota `PUT`. Isso fez o FastAPI estruturar o objeto retornado pelo banco na ordem exata definida pelos schemas.

### 3. Teste de Busca Flexível (`GET /obras/buscar`)

- **Retorno de sucesso:** pesquisar pelo termo parcial e minúsculo `"mat"` retornou a obra *Matrix* corretamente.
- **Solução estrutural:** o filtro em memória do Python (`titulo.lower() in obra.titulo.lower()`) foi refatorado para o método do SQLAlchemy para buscas case-insensitive: `.filter(models.Obra.titulo.ilike(f'%{titulo}%'))`.

### 4. Teste de Isolamento de Dados: Soft Delete (`GET` vs `PUT` status)

- **Retorno de sucesso:** após inativar a obra 1 (status `false`), acessá-la pelo ID na rota pública gerou o erro esperado: `404 Not Found: Nenhum resultado encontrado para o id: 1 (ou a obra está inativa)`. Na rota restrita (admin), ela continuou visível.
- **Solução estrutural:** inclusão de condições múltiplas obrigatórias nas consultas públicas: `.filter(models.Obra.id == id, models.Obra.ativo == True)`.

---

## Fase 2.1: Testes de Segurança e Autenticação (JWT)

### 1. Teste de Acesso Público e Bloqueio Restrito

- **Retorno de sucesso (público):** acesso liberado à rota `GET /obras` sem necessidade de token (status `200`).
- **Retorno de sucesso (restrito):** acesso bloqueado à rota `GET /admin/obras` sem envio de credenciais, retornando `401 Unauthorized` e `"detail": "Not authenticated"`.

### 2. Teste de Criação de Usuário e Conflito de Dependência (`POST /registro`)

- **Erro mapeado:** ao criar o primeiro usuário, o servidor retornou `500 Internal Server Error`, apontando `AttributeError: module 'bcrypt' has no attribute '__about__'`.
- **Causa:** incompatibilidade da biblioteca `passlib` com as versões mais recentes (4.1.0+) do `bcrypt`.
- **Solução implementada:** downgrade forçado da dependência (`pip install bcrypt==4.0.1`). Após a correção, o cadastro retornou corretamente o status `201 Created`.

### 3. Teste de Geração e Validação de Token (`POST /login`)

- **Retorno de sucesso:** geração correta do token JWT contendo `access_token` e `token_type` (status `200`).
- **Validação de injeção:** o uso do token ativo na rota restrita `GET /admin/obras` acionou a dependência `get_current_user`, liberando o acesso (status `200`).

### 4. Refinamento de Busca por ID e DRY (`GET /obras/{id}`)

- **Comportamento mapeado:** a rota pública de busca por ID bloqueava a visualização de obras inativas. Para o administrador editar essas obras no frontend, seria necessário duplicar a lógica criando uma rota `/admin/obras/{id}`.
- **Solução estrutural (DRY):** remoção do filtro de status (`models.Obra.ativo == True`) da rota pública `GET /obras/{id}`. As obras inativas continuam fora das rotas gerais de listagem e busca ("segurança por obscuridade"), o que evita a duplicação de rotas no backend.

---
[⬅️ Voltar ao índice](README.md)
