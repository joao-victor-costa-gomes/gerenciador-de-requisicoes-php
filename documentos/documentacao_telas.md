# TELAS

---

## 1. Área Pública e Autenticação (`/auth`)

Telas acessíveis por quem ainda não entrou no sistema:

- [ ] **Login (`login.php`):**
- Campos: E-mail e Senha.
- Links: "Criar nova conta" e "Esqueci minha senha".
- Feedback: Mensagens de erro de credenciais.

- [ ] **Cadastro de Solicitante (`register.php`):**
- Campos: Nome Completo, E-mail, Senha, Confirmar Senha.
- Nota: Cria apenas usuários nível "Cliente".

- [ ] **Esqueci Minha Senha (`forgot_password.php`):**
- Campo: E-mail.
- Botão: Enviar Link de Recuperação.

- [ ] **Redefinir Senha (`reset_password.php`):**
- Tela acessada via token do e-mail.
- Campos: Nova Senha, Confirmar Nova Senha.

---

## 2. Área do Cliente / Solicitante (`/client`)

Focada em simplicidade: abrir chamado e ver resposta.

- [ ] **Dashboard do Cliente (`home.php`):**
- Cards: "Meus Chamados", "Abrir Novo Chamado".
- Tabela: Lista dos meus chamados recentes (ID, Assunto, Status, Data).

- [ ] **Novo Chamado (`create_ticket.php`):**
- Formulário com: Assunto, Categoria (Select vindo do banco), Mensagem (Textarea), Upload de Arquivo.

- [ ] **Detalhes do Chamado (`view_ticket.php`):**
- Cabeçalho: ID, Status (Badge), Prioridade.
- Timeline: Mostra a mensagem original + Respostas do Admin + Réplicas do cliente.
- Área de Resposta: Campo para enviar nova mensagem no chamado.
- Log: Histórico visual (ex: "Status mudou para Resolvido em...").

- [ ] **Meu Perfil (`profile.php`):**
- Editar Avatar (Upload).
- Editar Nome.
- Alterar Senha (Senha atual + Nova senha).

--- 

## 3. Área do Administrador / Gestor (`/admin`)

Focada em gestão, métricas e controle.

- [ ] **Dashboard Geral (`dashboard.php`):**
- KPI Cards: Chamados Abertos, Críticos Pendentes, Aguardando Resposta.
- Tabela Principal: Listagem de TODOS os chamados.
- Filtros: Barra lateral ou topo para filtrar por Status, Prioridade, Responsável e Data.
- Paginação: Controles de página (1, 2, 3, Próximo).

- [ ] **Gestão do Chamado (manage_ticket.php):**
- Pode ser a mesma view_ticket.php do cliente, mas com poderes extras visíveis apenas para admin:
- Painel Lateral de Ações:
- - Mudar Status (Select).
- - Mudar Prioridade (Select).
- - Atribuir Responsável/Departamento (Select).

- [ ] **Lista de Usuários (`users.php`):**
- Tabela com todos os usuários cadastrados.
- Ações: Ver perfil, Bloquear acesso (Soft delete).
- Botão: "Novo Administrador".

- [ ] **Novo Administrador (`create_admin.php`):**
- Formulário similar ao registro, mas acessível apenas por admins logados.
- Define o nível de acesso como "Admin" automaticamente.

- [ ] **Gestão de Categorias (`categories.php`):**
- Lista de categorias existentes (ex: Hardware, Software).
- Formulário simples para Adicionar/Editar/Desativar categoria.

---

## 4. Partials (Componentes Reutilizáveis)

Arquivos que não são telas inteiras, mas compõem o layout.

- [ ] **Sidebar / Navbar (`sidebar.php`):**
- Menu la- teral que muda de acordo com o nível (Admin vê menu "Usuários", Cliente não).

- [ ] **Header (`topbar.php`):**
- Mostra foto do usuário, nome e botão Sair.

- [ ] **Footer (`footer.php`):**
- Copyright e scripts JS comuns.

- [ ] **Alertas (`flash_messages.php`):**
- O componente que renderiza o $_SESSION['flash'] (Sucesso/Erro).

---