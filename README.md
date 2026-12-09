# 🎭 Mascarada — Loja Virtual de Fantasias

Trabalho de **Desenvolvimento Web 2**: loja virtual de fantasias (adulto, infantil, pet, máscaras e acessórios) feita com **PHP puro + MySQL**, **JavaScript/AJAX** e um **painel administrativo SPA em React + React Router**.

| | |
|---|---|
| **Integrantes** | _preencher: Nome Sobrenome (RA)_ |
| **Repositório Git (público)** | <https://github.com/joaocoronas/mascarada-loja> |
| **Endereço do sistema** | Não hospedado — apresentação feita pelo código-fonte (pode ser executado localmente, ver [Como executar](#-como-executar-localmente-opcional)) |
| **Banco de dados** | [`database/mascarada.sql`](database/mascarada.sql) (MySQL / MariaDB) |

**Contas de teste** (já inseridas pelo SQL)

| Perfil | E-mail | Senha |
|---|---|---|
| Administrador | admin@mascarada.com.br | Admin@123 |
| Cliente | cliente@mascarada.com.br | Cliente@123 |

---

## ✅ Requisitos do trabalho × onde estão no código

| Requisito | Arquivo(s) |
|---|---|
| HTML/CSS com Bootstrap | Bootstrap 5.3 via CDN em [`includes/header.php`](includes/header.php); estilos próprios em [`assets/css/style.css`](assets/css/style.css) |
| **React + React Router** | Painel admin inteiro: [`admin-react/src`](admin-react/src). Rotas em [`App.jsx`](admin-react/src/App.jsx) (`HashRouter`, `Routes`, `Route`, `NavLink`, `useParams`, `useNavigate`). Build pronto em [`admin/app`](admin/app), carregado por [`admin/index.php`](admin/index.php) |
| Sem frameworks/bibliotecas PHP | Só PHP nativo: PDO, `password_hash`, `mail()`, sockets (SMTP) e cURL (IA) |
| Banco com 6–8 tabelas | 8 tabelas em [`database/mascarada.sql`](database/mascarada.sql): `usuarios`, `categorias`, `temas`, `produtos`, `produto_tema`, `pedidos`, `pedido_itens`, `contatos` |
| Login (1) | [`login.php`](login.php) — `password_verify` + `session_regenerate_id` |
| Recuperação de senha (2) | [`recuperar-senha.php`](recuperar-senha.php) gera token (só o hash SHA-256 vai ao banco, expira em 1 h) e envia por e-mail → [`redefinir-senha.php`](redefinir-senha.php) |
| Cadastro de foto salvando em arquivo (3) | [`cadastro.php`](cadastro.php) e [`perfil.php`](perfil.php) → função `salvar_imagem_upload()` em [`includes/funcoes.php`](includes/funcoes.php) grava em `uploads/usuarios/` (tipo real com `finfo`, máx. 2 MB, nome aleatório) |
| Cadastro de usuário com validação front e back | [`cadastro.php`](cadastro.php): HTML5 (`required`, `pattern`, `minlength`, `type=email`) + JS em [`assets/js/app.js`](assets/js/app.js) (confirmação e força da senha, tamanho do arquivo, máscara de telefone) + PHP (funções `validar_*` em [`includes/funcoes.php`](includes/funcoes.php)) |
| Termos de serviço e política de plágio (LGPD) | [`termos.php`](termos.php): termos, privacidade/LGPD, cookies, plágio e direitos autorais, uso de IA. Aceite obrigatório no cadastro (`usuarios.aceite_termos_em`). Em [`perfil.php`](perfil.php): baixar meus dados (JSON) e excluir conta (anonimização) |
| Fale conosco com validação e envio de e-mail via PHP | [`contato.php`](contato.php) + [`includes/mailer.php`](includes/mailer.php) (`mail()` nativo ou cliente SMTP escrito com sockets). Também grava na tabela `contatos` |
| Meta tags de plágio + OG nas páginas públicas | [`includes/header.php`](includes/header.php): `author`, `copyright`, `plagiarism`, `rights`, `dcterms.*`, `og:*`, `twitter:*`, `canonical` e JSON-LD. SEO/GEO extra: [`sitemap.php`](sitemap.php), [`robots.txt`](robots.txt), [`llms.txt`](llms.txt) |
| Detalhe "get one" dinâmico (1 PHP para todos) | [`detalhe.php`](detalhe.php) — array `$recursos`: `?recurso=produto&id=1`, `?recurso=categoria&id=2`, `?recurso=tema&id=3` |
| Carrinho de compras (n..n) com botão de compra | Botão **Comprar** em [`detalhe.php`](detalhe.php) envia para [`carrinho.php`](carrinho.php); `finalizar_pedido()` grava `pedidos` + `pedido_itens` em transação e baixa o estoque |
| 2 cadastros simples | **Categorias** e **Temas**: [`CrudSimples.jsx`](admin-react/src/pages/CrudSimples.jsx) → `crud_simples()` em [`api/admin.php`](api/admin.php) |
| 1 cadastro 1..n | **Produtos** (cada produto tem 1 categoria): [`ProdutoForm.jsx`](admin-react/src/pages/ProdutoForm.jsx) → `produtos()` em [`api/admin.php`](api/admin.php) |
| 2 cadastros n..n | **Produto × Temas** (`produto_tema`, checkboxes no form de produto) e **Pedido × Produtos** (`pedido_itens`, criado pelo carrinho e gerenciado em [`Pedidos.jsx`](admin-react/src/pages/Pedidos.jsx)) |
| 2 telas de listagem públicas | [`produtos.php`](produtos.php) (catálogo com filtros) e [`categorias.php`](categorias.php) (categorias e temas) |
| Validação front e back | Em todos os formulários e em [`api/admin.php`](api/admin.php), que devolve erros por campo para o React |
| Recurso com LLM | **Assistente IA**: [`assistente.php`](assistente.php) + [`api/assistente.php`](api/assistente.php). No admin: botão **Gerar com IA** na descrição do produto. Integração em [`includes/llm.php`](includes/llm.php) (Gemini, Groq ou OpenRouter) |
| Logs em arquivo de todas as rotas/ações | [`includes/logger.php`](includes/logger.php) grava em `logs/app.log`: toda requisição (`log_rota()`, chamada em [`includes/bootstrap.php`](includes/bootstrap.php)) + cada ação (`LOGIN_SUCESSO`, `PEDIDO_CRIADO`, `ADMIN_CRIOU`, `EMAIL_ENVIADO`…). Tela de visualização: [`Logs.jsx`](admin-react/src/pages/Logs.jsx). Exemplo de saída: [`docs/exemplo-app.log`](docs/exemplo-app.log) |
| Arquivo PHP só para conexão | [`includes/conexao.php`](includes/conexao.php) |
| Cabeçalho e rodapé incluídos | [`includes/header.php`](includes/header.php) e [`includes/footer.php`](includes/footer.php) |
| AJAX e SPA | AJAX em [`assets/js/app.js`](assets/js/app.js): busca do catálogo ([`api/busca.php`](api/busca.php)), adicionar ao carrinho ([`api/carrinho.php`](api/carrinho.php)) e assistente IA. SPA: painel admin em React |

---

## 📁 Estrutura

```
mascarada-loja/
├── index.php, produtos.php, categorias.php, detalhe.php      páginas públicas
├── carrinho.php, assistente.php, contato.php, termos.php
├── login.php, logout.php, cadastro.php, recuperar-senha.php, redefinir-senha.php
├── perfil.php, meus-pedidos.php                              área do cliente
├── sitemap.php, robots.txt, llms.txt                         SEO / GEO
├── includes/    config, conexao, logger, funcoes, mailer, llm, header, footer, bootstrap
├── api/         busca.php, carrinho.php, assistente.php (AJAX) e admin.php (API REST do React)
├── admin/       index.php (protege e carrega a SPA) + app/ (build do React)
├── admin-react/ código-fonte React (Vite)
├── assets/      css, js, imagens
├── uploads/     fotos de usuários e imagens de produtos (sem execução de PHP)
├── logs/        app.log e emails.log (bloqueados por .htaccess)
├── docs/        exemplo de log e telas do sistema
└── database/    mascarada.sql
```

## 🗄️ Banco de dados

```
categorias 1 ──< produtos >──< produto_tema >── temas
                    │
usuarios 1 ──< pedidos 1 ──< pedido_itens >── produtos
contatos (Fale conosco)
```

## 🔄 Fluxo de uma requisição

1. Toda página começa com `require 'includes/bootstrap.php'`, que carrega config, conexão, funções, inicia a sessão e **grava a rota no log**.
2. A página valida os dados (PHP), usa `db()` com *prepared statements* e chama `registrar_log('ACAO', [...])`.
3. A saída usa `includes/header.php` + conteúdo + `includes/footer.php`.
4. As chamadas AJAX vão para `api/*.php`, que respondem em JSON.

## 🖼️ Telas e evidências

Capturas do sistema funcionando (todas em [`docs/telas`](docs/telas)):

| Catálogo com busca AJAX | Assistente IA |
|---|---|
| ![Catálogo](docs/telas/02-catalogo-busca-ajax.jpg) | ![Assistente IA](docs/telas/11-assistente-ia.jpg) |
| **Carrinho** | **Painel admin (React) — produto 1..n e n..n** |
| ![Carrinho](docs/telas/09-carrinho.jpg) | ![Produto](docs/telas/18-admin-produto-1n-nn.jpg) |
| **Pedido n..n no admin** | **Logs do sistema** |
| ![Pedido](docs/telas/19-admin-pedido-nn.jpg) | ![Logs](docs/telas/21-admin-logs.jpg) |

- [`docs/exemplo-app.log`](docs/exemplo-app.log): log gerado durante o teste completo (cadastro com foto, busca, carrinho, pedido, IA, fale conosco, recuperação de senha e ações no admin).
- [`docs/exemplo-emails.log`](docs/exemplo-emails.log): cópia dos e-mails gerados. No teste local não havia servidor de e-mail, por isso o log registra `EMAIL_FALHOU`; com SMTP configurado aparece `EMAIL_ENVIADO`.

---

## ▶️ Como executar localmente (opcional)

1. Copie a pasta para `htdocs` (XAMPP) e inicie Apache e MySQL.
2. No phpMyAdmin, crie o banco `mascarada` (utf8mb4) e **importe** `database/mascarada.sql`.
3. Os padrões de `includes/config.php` já usam `root` sem senha. Ajuste se o seu for diferente.
4. Acesse `http://localhost/mascarada-loja/`.

Ou, com PHP 8.1+ instalado: `php -S localhost:8080` dentro da pasta e acesse `http://localhost:8080`.

**E-mail:** usa `mail()` do PHP. Localmente costuma não sair; nesse caso cada envio aparece em `logs/emails.log`, e com `MODO_DEMO` ligado o link de recuperação de senha também é mostrado na tela. Para envio real, preencha os campos `SMTP_*` em `includes/config.php`.

**IA:** coloque uma chave grátis do Gemini (<https://aistudio.google.com/apikey>) em `LLM_API_KEY`. Sem chave, o assistente usa uma busca por palavras-chave.

**React:** o build já está em `admin/app`. Para alterar o código: `cd admin-react && npm install && npm run build`.

## 🔒 Segurança aplicada
Prepared statements (PDO) • `password_hash` • token CSRF em todos os formulários e chamadas AJAX • `htmlspecialchars` em toda saída • validação do tipo real dos uploads • pasta de uploads sem execução de PHP • `session_regenerate_id` no login • token de recuperação guardado só como hash • honeypot e limite de envio no Fale conosco • limite de uso da IA por sessão • logs com senhas/tokens mascarados.

## 📚 Bibliotecas de terceiros
Bootstrap 5.3 e Bootstrap Icons (CSS, via CDN), React 18, React Router 6 e Vite (apenas no painel admin). Nenhuma biblioteca PHP.
