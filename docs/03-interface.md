# 🎨 Interface: Documentação de Estrutura Visual (SPA)

**Padrão arquitetural:** Single-Page Application (SPA) utilizando o estado da sessão (`st.session_state`) e modais nativos do Streamlit (`@st.dialog`).

**Paleta de cores:** modo escuro nativo (`[theme] base="dark"`), com botões de destaque utilizando a cor primária de contraste para garantir visibilidade.

> ℹ️ Este documento descreve o escopo visual definido no início da Fase 3. Ajustes feitos durante o desenvolvimento, como o botão "Restrito" renomeado para "Cadastrar" e o botão "Página Inicial" da edição substituído por "Cancelar", estão registrados no [Diário de Bordo](02-diario-de-bordo.md).

## 1. Barra de Navegação Superior

Barra fixa presente no topo de todas as telas.

- **Esquerda (logo):** botão `[ WWIT ]`. Ao ser clicado, reseta a navegação e retorna o usuário à tela inicial neutra.
- **Centro (título):** texto descritivo e não interativo: *Wanna Watchit*.
- **Direita (autenticação):**
  - **Visitantes:** botão `[ Login ]`, que aciona a janela modal de autenticação.
  - **Admin logado:** exibição do nome do administrador e botão `[ Sair ]` para realizar o logout.

## 2. Modal de Login

Janela flutuante acionada pelo botão de Login na barra superior.

- **Campos:**
  - Usuário (input de texto);
  - Senha (input de texto oculto).
- **Ação:** botão `[ Acessar ]`.
- **Lógica:**
  - **Falha:** retorna mensagem de erro em tela informando o motivo.
  - **Sucesso:** o sistema armazena o token JWT e recarrega a interface, liberando o acesso às rotas `/admin` da API.

## 3. Tela Inicial: Home (Busca)

Interface neutra e centralizada ao entrar no sistema.

- **Header:** texto centralizado e sugestivo: *"O que vamos assistir hoje?"*.
- **Bloco de pesquisa:**
  - Campo de texto comprido com bordas arredondadas e placeholder translúcido *"Exemplo: Interestelar"*;
  - Botão redondo de submissão com ícone de lupa `[ 🔍 ]` ao final do campo (aciona a busca).
- **Bloco de ações (inferior):**
  - Botão arredondado `[ Lista Completa ]`, posicionado abaixo da busca;
  - **Condicional (apenas admin):** botão `[ Restrito ]`, com cor de contraste, posicionado ao lado do botão de lista completa, que redireciona para a interface CRUD.

## 4. Tela de Resultados (Catálogo de Obras)

Substitui o bloco de pesquisa, exibindo os resultados em grade.

- **Visualização:** layout em cards (múltiplas colunas por linha).
- **Estrutura de cada card:**
  - **Título:** fonte em destaque;
  - **Subtítulo:** autor da obra e nota (⭐);
  - **Sinopse:** texto corrido contido dentro de um expansor clicável, para manter os cards simétricos;
  - **Condicional (apenas admin):** botões de atalho no rodapé do card para as rotas restritas `[ Editar ]` e `[ Inativar/Ativar ]`.

## 5. Tela da Área Restrita (Menu Admin / CRUD)

Acessada pelo botão "Restrito" da Home, alterando dinamicamente o conteúdo central.

- **Seleção de tarefa:** botões de roteamento interno, como `[ + Cadastrar Nova Obra ]` e `[ ✏️ Editar Obras ]`.
- **Formulário dinâmico:** exibe os campos necessários para a ação escolhida (título, autor, nota e área de texto para sinopse).
- **Rodapé do formulário (ações):**
  - `[ Limpar ]`: apaga os dados digitados nos campos;
  - `[ Finalizar ]`: executa a comunicação com a API (salvar/atualizar);
  - `[ Página Inicial ]`: redireciona o administrador de volta à tela neutra de busca.

---
[⬅️ Voltar ao índice](README.md)
