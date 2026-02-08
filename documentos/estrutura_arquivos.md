```
/service-desk
│
├── .env                  # Variáveis de ambiente (Banco, Email, Senha Admin)
├── .gitignore            # Ignorar vendor, .env e uploads
├── composer.json         # Dependências (vlucas/phpdotenv, etc)
├── composer.lock
├── readme.md             # Documentação
│
├── public/               # ÚNICA pasta acessível pelo navegador
│   ├── index.php         # Ponto de entrada (O Router começa aqui)
│   ├── .htaccess         # Redireciona tudo para index.php (Apache)
│   └── assets/
│       ├── css/          # Estilos (Bootstrap customizado)
│       ├── js/           # Scripts (Validações, Charts.js)
│       ├── img/          # Logotipos, ícones
│       └── uploads/      # Onde os anexos dos chamados são salvos
│
├── src/                  # O "Cérebro" (Backend PHP Puro)
│   ├── Config/           # Configurações globais
│   │   └── Database.php  # Conexão PDO (Singleton)
│   │
│   ├── Controllers/      # Controladores
│   │   ├── Auth/         # Login, Register, PasswordReset
│   │   ├── Admin/        # Dashboard, Gerenciar Usuários, Responder Chamado
│   │   └── Client/       # Abrir Chamado, Meus Chamados
│   │
│   ├── Models/           # Acesso ao Banco (User, Ticket, Category, Comment)
│   │
│   ├── Core/             # O "Framework" (Classes Base)
│   │   ├── Router.php    # A classe que decide qual Controller chamar
│   │   ├── Controller.php# Classe pai (carrega views)
│   │   └── Request.php   # Limpa e organiza $_POST e $_GET
│   │
│   ├── Middlewares/      # Guardiões (Segurança)
│   │   ├── AuthMiddleware.php  # Verifica se está logado
│   │   └── AdminMiddleware.php # Verifica se é Admin
│   │
│   └── Utils/            # Ferramentas Auxiliares
│       ├── Csrf.php      # Proteção contra ataques em formulários
│       ├── Flash.php     # Mensagens de erro/sucesso
│       └── Upload.php    # Classe para tratar o envio de arquivos
│
├── views/                # Telas (HTML + PHP simples)
│   ├── layouts/          # O esqueleto (HTML base, Header, Footer)
│   │   ├── main.php      # Layout principal
│   │   └── auth.php      # Layout limpo para login
│   │
│   ├── auth/             # Telas de login/registro
│   ├── admin/            # Telas do painel admin
│   ├── client/           # Telas do painel cliente
│   └── partials/         # Sidebar, Navbar, Alerts
│
└── vendor/               # Gerado pelo Composer
```