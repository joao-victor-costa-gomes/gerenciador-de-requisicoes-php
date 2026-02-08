# REQUISITOS DO SISTEMA 

---

## Módulo 1 - Controle de Acesso

- [ ] **Login / Cadastro:** O usuário poderá se registrar no sistema e fazer login (com proteção contra força-bruta e hash de senha moderno).

- [ ] **Cadastro de Administrador:** Só um administrador poderá cadastrador outro administrador.

- [ ] **Níveis de Acesso:**
- `Cliente/Solicitante` - Abre chamados e vê apenas os seus.
- `Gestor/Admin` - Vê tudo, gerencia usuários e vê relatórios.

- [ ] **Perfil de Usuário:** O usuário poderá sua foto de avatar, nome e senha. 

- [ ] **Recuperação de Senha:** O usuário poderá alterar sua senha através de um link enviado por e-mail.

- [ ] **Cadastro Prévio de Admin:** O sistema já virá com um usuário administrador pré-cadastrado, através de variáveis informados em um arquivo de configuração.

---

## Módulo 2 - Gestão de Solicitações

### Criação de solicitações

- [ ] **Formulário de Solicitações:** Será possível preencher um formulário para criar solicitações para o administrador resolver, ele terá os seguintes campos: 
- ``Assunto``
- ``Tipo do Problema`` (Não será hard-coded)
- ``Mensagem``
- ``Arquivo de Anexo``

### Gerenciamento de solicitações pelo administrador

- [ ] **Nível de Prioridade:** O administrador poderá definir um nível de prioridade para cada solicitação (Baixa, Média, Alta, Crítica).

- [ ] **Definição de Responsável:** O administrador poderá definir qual departamento será responsável pela resolução do problema.

- [ ] **Definição de Status:** O administrador poderá definir o status da solicitação (Aberto, Em Análise, Em Progresso, Resolvido, Fechado).

- [ ] **Reposta do Administrador:** O administrador poderá deixar um comentário nas solicitações que foram feitas que podem ser visualizadas pelos autores das solicitações. E os autores podem responder de volta.

---

## Módulo 3 - Histórico

- [ ] **Log de Atividades:** Se o status mudou de "Aberto" para "Em Progresso", o sistema registra automaticamente.

- [ ] **Soft Delete das Solicitações:** Nunca apagar registros do banco (DELETE). Criar uma coluna deleted_at. Se ela tiver data, o sistema esconde, mas o dado continua lá para auditoria.

---

## Módulo 4 - Dashboard

- [ ] **Cards de Resumo:**
- Total de Chamados Abertos.
- Chamados Críticos Pendentes.
- Meus Chamados.

- [ ] **Mostrar chamados:** Seção que mostra os chamados abertos em nível de prioridade, de cima pra baixo.

- [ ] **Filtros Avançados:** Filtrar por Data, Status, Prioridade ou Nome do Usuário.

- [ ] **Paginação:** Se tiver 1000 chamados, mostrar de 10 em 10

--- 

## Módulo 5 - Segurança e Arquitetura

[ ] **Proteção CSRF (Cross-Site Request Forgery):** Gerar um token único em cada formulário para garantir que a requisição veio do seu site mesmo.

[ ] **Flash Messages:** Mensagens de sucesso/erro que somem após o reload.

[ ] **Router Real:** Uma classe Router que gerencia todas as rotas do sistema.

---

# SPRINTS

**Sprint 1** - Banco de Dados + Autenticação (Login/Logout) + Router básico.

**Sprint 2** - CRUD de Solicitações (Criar e Listar com paginação).

**Sprint 3** - Detalhes da Solicitação (Comentários e mudança de Status).

**Sprint 4** - Dashboard e Filtros.

---