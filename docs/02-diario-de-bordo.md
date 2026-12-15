# 📓 Diário de Bordo

**Nome:** Felipe Pinto Banda
**Título do Projeto:** Wanna Watchit (WWIT)

**Resumo:** O sistema é uma enciclopédia de obras audiovisuais. Ele permite que o usuário faça buscas das avaliações de obras catalogadas, enquanto administradores possuem controle total do catálogo.

---

## Fase 0: Prólogo

**22/09/2026**
- Início dos estudos sobre API, FastAPI e Swagger.

**23/09/2026**
- Desenvolvimento de um pequeno projeto para prática de FastAPI e Swagger: ([PJ_003_API_Calculadora](https://github.com/Felipe-Banda/prog-python/tree/main/Projetos/PJ_003_API_Calculadora)).
- Pesquisa sobre Docker para estruturação do escopo do projeto.

**24/09/2026 – 26/09/2026**
- Definição de escopo e documentação do projeto.

## Fase 1: Fundação

**28/09/2026 – 06/10/2026**
- Validação das regras de negócio.
- Estruturação da API.
- Realização de testes na API, utilizando banco de dados em memória (`fake_db`):
  - **Área Pública:**
    - Listagem de obras ativas;
    - Busca por fragmentos de título;
    - Filtro de saída.
  - **Área Restrita:**
    - Cadastro de novas obras com bloqueio de duplicata de ID;
    - Atualização completa e parcial de dados;
    - Ativação e inativação de obras cadastradas.
- Execução e aprovação de um plano de testes, cobrindo cenários de sucesso, filtros e tratamento de exceções.

## Fase 2: Estruturação

**07/10/2026**
- Alteração de stacks:
  - Banco de dados: MySQL → SQLite;
  - Front-end: Streamlit → Flask.
- Máquina virtual: WSL 2 seria utilizado para subir o servidor com Docker.

**28/10/2026**
- Criação do repositório `WWIT_WannaWatchit` para versionamento e acompanhamento do desenvolvimento do projeto.

**29/10/2026**
- Estruturação do `docker-compose.yml`.
- Commit dos arquivos iniciais:
  - `main.py` → API;
  - `schemas.py` → formatação de saída.

**05/11/2026**
- Alteração de stacks:
  - O WSL 2 não será utilizado, pois a necessidade do servidor Docker foi descartada com a escolha do SQLite no lugar do MySQL;
  - Exclusão do arquivo `docker-compose.yml`;
  - Realizadas as alterações necessárias nos arquivos que haviam sido estruturados para atender ao MySQL (`database.py`, `models.py`, `main.py` e `schemas.py`);
  - Será mantido o uso de Streamlit em vez de Flask, por ter um melhor alinhamento com a linguagem Python e não necessitar do uso de HTML e CSS.
- Implementação do SQLAlchemy ORM e dos modelos de dados para o SQLite.
- Preparação do `schemas.py` para o ORM e configuração de injeção de sessão no `main.py`.
- Substituição do `fake_db` por banco real com integração SQLAlchemy nas rotas.
- Realização de testes de regressão com SQLite.

**06/11/2026**
- Confecção de documento descritivo da interface visual do sistema.
- Início da interface adiado devido à ausência da rota de autenticação de admin. Em sequência, retorno à Fase 2 para estruturar as alterações necessárias.

**09/11/2026**
- Estruturação do sistema de login no SQLite e FastAPI:
  - **Banco de dados:** adição da tabela `User` no arquivo `models.py`;
  - **Validação:** criação dos moldes de dados para login e resposta de token no arquivo `schemas.py`;
  - **Segurança e rotas:** implementação da lógica de criptografia, rota de validação de login e blindagem das rotas `/admin` no `main.py`.
- Conclusão das alterações da Fase 2, pendente a realização de testes de regressão.

**11/11/2026**
- Execução de testes de regressão no Swagger para verificação do sistema de autenticação.
- Resolução de conflito de versão da biblioteca `bcrypt` (v4.0.1).
- Remoção do filtro de status da rota `GET /obras/{id}`.
- Testes de regressão e alterações da Fase 2 finalizados.

## Fase 3: Interface

**11/11/2026**
- Definição de escopo da interface visual ([Interface](03-interface.md)).
- Criação do arquivo `app.py`, estruturado no padrão Single-Page Application, utilizando o gerenciamento de estado.
- Desenvolvimento da barra de navegação e roteamento de telas.
- Integração do frontend com a API:
  - Construção do modal de login;
  - Validação com armazenamento do token JWT.
- Ajuste da barra de navegação superior e dos botões de ação.

**12/11/2026**
- Conexão do campo de busca e dos botões da Home com as rotas GET da API.
- Implementação do design de cards expansíveis na tela de resultados.
- Configuração do frontend para buscas do administrador, garantindo a exibição de obras inativas para perfis admin.
- Implementação das chamadas em cascata para o correto preenchimento dos cards.
- Ajuste na conexão do botão de alteração de status do frontend com a API.
- Na página de edição: substituição do botão "Página Inicial" pelo botão "Cancelar".
- Implementação de redirecionamento automático para a Home após o CRUD.
- Ordenação alfabética na tela de resultados.
- Redistribuição dos botões na Home da área restrita.
- O botão "Restrito" foi renomeado para "Cadastrar".
- Inclusão de rodapé com dados do desenvolvedor.

## Fase 4: Deploy

**12/11/2026**
- Preparação para o deploy e infraestrutura:
  - Criação de arquivos `Dockerfile` para isolar as aplicações em containers;
  - Configuração do `docker-compose.yml`;
  - Refatoração do `API_URL` no `app.py`.

**13/11/2026**
- Deploy na AWS EC2 realizado com sucesso:
  - **Site:** http://13.58.103.151:8501/
  - **API:** http://13.58.103.151:8000/docs

---
[⬅️ Voltar ao índice](README.md)
