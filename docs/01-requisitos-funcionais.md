# 📋 Requisitos Funcionais (RF)

| ID | Requisito | Descrição |
|----|-----------|-----------|
| RF01 | Busca por Obras | O sistema deve permitir que qualquer usuário pesquise filmes ou séries por título. |
| RF02 | Resultado de Busca | O sistema deve exibir uma lista de obras correspondentes à busca realizada. |
| RF03 | Busca Vazia | Ao realizar uma busca vazia, o sistema deve retornar uma mensagem orientando o usuário a preencher o campo de busca. |
| RF04 | Detalhes da Obra | Ao selecionar uma obra da lista de resultados, o sistema deve exibir sua página detalhada, contendo: título da obra, nota de avaliação, sinopse e autor(a). |
| RF05 | Autenticação | O sistema deve possuir uma rota de login para acesso autenticado de administradores através de suas credenciais. |
| RF06 | Cadastro de Obras | O sistema deve permitir que administradores criem novos registros de obras informando título, nota, sinopse e autor(a). |
| RF07 | Validação de ID existente | Ao realizar o cadastro de novas obras, o sistema deve verificar se o ID que está sendo cadastrado já existe no banco de dados. |
| RF08 | Edição de Obras | O sistema deve permitir que administradores atualizem as informações de obras já cadastradas. |
| RF09 | Inativação de Obras | O sistema deve permitir que administradores ocultem uma obra cadastrada. O registro não deve ser apagado do banco de dados, mas deve receber status de "oculto", deixando de aparecer nos resultados de busca dos convidados. |
| RF10 | Reativação de Obras | O sistema deve permitir que administradores reativem obras ocultas (inativadas anteriormente). |

---
[⬅️ Voltar ao índice](README.md)
