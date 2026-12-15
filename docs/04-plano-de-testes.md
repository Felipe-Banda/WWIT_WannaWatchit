# 🧪 Plano de Testes

## 🛡️ 1. Autenticação e Segurança

| ID | Cenário de Teste | Ação | Resultado Esperado | Status |
|----|------------------|------|--------------------|:------:|
| AUTH-01 | Login com credenciais inválidas | Na Home, clique em "Login", insira usuário/senha incorretos e clique em "Acessar". | O sistema exibe a mensagem de erro "Usuário ou senha incorretos" e não libera o acesso admin. | ✔️ |
| AUTH-02 | Login com sucesso | Insira credenciais válidas e clique em "Acessar". | O modal fecha, a barra superior exibe "Sair" e a Home exibe a visão admin (duas linhas de botões, com "Cadastrar"). | ✔️ |
| AUTH-03 | Logout (Sair) | Estando logado, clique em "Sair" na barra superior. | A sessão é encerrada, os botões restritos somem da Home e o botão superior volta a ser "Login". | ✔️ |
| AUTH-04 | Bloqueio de rota restrita | Como visitante (deslogado), tente acessar diretamente a rota de edição ou criação (se aplicável). | O acesso é negado (ou o botão simplesmente não existe para o visitante). Se o estado for forçado, a tela admin exibe "Acesso negado." | ✔️ |

## 👁️ 2. Visão do Visitante (Pública)

| ID | Cenário de Teste | Ação | Resultado Esperado | Status |
|----|------------------|------|--------------------|:------:|
| VIS-01 | Busca por obra ativa | Deslogado, digite o nome de uma obra ativa no campo de busca e clique em "🔍 Buscar". | Redireciona para Resultados. A obra aparece no card expansível, em ordem alfabética (se houver mais de uma). | ✔️ |
| VIS-02 | Busca vazia ou inexistente | Clique em "Buscar" com o campo vazio e, depois, com um termo que não existe. | Aparecem os alertas "Digite um termo para buscar" e "Nenhuma obra encontrada para esta busca". | ✔️ |
| VIS-03 | Lista Completa pública | Clique em "Lista Completa". | Redireciona para Resultados. Apenas obras ativas são exibidas, em ordem alfabética. Obras inativas ficam ocultas. | ✔️ |
| VIS-04 | Ausência de controles admin | Na tela de Resultados, expanda um card e verifique o rodapé. | Nenhuma tarja de inativo, botão "Editar" ou botão "Status" deve estar visível no card. | ✔️ |

## ⚙️ 3. Visão do Administrador (CRUD)

| ID | Cenário de Teste | Ação | Resultado Esperado | Status |
|----|------------------|------|--------------------|:------:|
| ADM-01 | Cadastro de nova obra | Logado, clique em "Cadastrar". Preencha todos os campos corretamente e clique em "Finalizar". | Um toast de sucesso aparece e o sistema redireciona automaticamente para a Home. | ✔️ |
| ADM-02 | Validação de campo obrigatório | Tente cadastrar uma obra deixando o campo "Título" em branco e clique em "Finalizar". | Aparece o alerta "O campo Título é obrigatório!". O sistema não tenta salvar e permanece na tela. | ✔️ |
| ADM-03 | Alteração de status | Logado, vá em "Lista Completa" e clique no botão "Inativar" de uma obra. | O toast de sucesso aparece, a tela recarrega, o card exibe a tarja ⚠️ Obra Inativa e o botão muda para "Ativar". | ✔️ |
| ADM-04 | Busca por obra inativa | Pesquise uma obra inativada usando o botão "🔍 Buscar" do admin. | A obra é encontrada e exibida (devido ao uso da rota restrita e ao envio do token no cabeçalho). | ✔️ |
| ADM-05 | Edição de obra | Na Lista Completa, clique em "Editar". Altere o autor ou a nota e clique em "Finalizar". | Os campos vêm preenchidos automaticamente. Após finalizar, o toast aparece, os dados são atualizados e o sistema redireciona para a Home. | ✔️ |

## 🎨 4. UI, UX e Navegação (Frontend State)

| ID | Cenário de Teste | Ação | Resultado Esperado | Status |
|----|------------------|------|--------------------|:------:|
| UX-01 | Limpeza de cache no cadastro | Clique em "Cadastrar", desista (clique em "Cancelar") e clique em "Cadastrar" novamente. | O formulário deve estar 100% limpo, sem resquícios do que foi digitado anteriormente. | ✔️ |
| UX-02 | Alinhamento da Home | Verifique a disposição dos botões na tela Home estando logado. | Os botões "Buscar" e "Lista Completa" ocupam a linha 1 simetricamente; o botão "Cadastrar" fica centralizado na linha 2. | ✔️ |
| UX-03 | Botão "Cancelar" | Na tela de edição, clique em "Cancelar". | O sistema limpa o estado, não salva nada e retorna para a tela de Resultados, mantendo o fluxo do usuário intacto. | ✔️ |

---
[⬅️ Voltar ao índice](README.md)
