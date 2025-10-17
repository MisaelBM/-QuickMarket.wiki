# Introdução

O back-end do QuickMarket é um serviço em PHP responsável por autenticação, catálogos de mercados, carrinho, pedidos, cupons e avaliações. Ele expõe uma API HTTP simples baseada em rotas, com retorno JSON e integração ao Supabase via biblioteca embutida. Esta documentação segue a organização do Wiki oficial e referencia seus conceitos onde aplicável.

**Referência:** [[Wiki do projeto](https://github.com/MisaelBM/-QuickMarket/wiki)](https://github.com/MisaelBM/-QuickMarket/wiki)

## Stack Tecnológica

- **Linguagem:** PHP 8+
- **Roteamento:** Implementação própria (`App\Routes\Route`)
- **Autoload:** Composer (PSR-4)
- **Banco de Dados:** Supabase (Postgre)
- **Seed de dados:** script PHP com Faker

## Estrutura de Pastas

Pastas principais:

- **`app/`**
  - **`Controllers/`:** controladores HTTP (ex.: `AuthController`, `MercadoController`, `CartController`)
  - **`Database/`:** conexão (`Database.php`) e repositórios (ex.: `SessionRepository.php`)
  - **`Handlers/`:** utilitários (ex.: `readEnv.php`)
  - **`Models/`:** acesso a dados por domínio (ex.: `Mercado.php`, `Cart.php`, `Coupon.php`, `Review.php`)
  - **`Routes/`:** definição e resolução de rotas (ex.: `web.php`)
  - **`Request.php`:** abstração de request/response JSON e autenticação por token
- **`config/`:** bootstrap e tratamento de exceções globais
- **`public/`:** `index.php` para front-controller (entrada HTTP)
- **`scripts/`:** `seed.php` p/ popular base de dados
- **`vendor/`:** dependências do Composer

**Composer (autoload e scripts):**

```json
{
  "autoload": {
    "psr-4": { "App\\": "app/", "Config\\": "config/" }
  },
  "require-dev": { "fakerphp/faker": "^1.24" },
  "scripts": {
    "seed": "php scripts/seed.php",
    "seed:fresh": "php scripts/seed.php --fresh"
  }
}
```
## Diagrama de Classes UML

<img width="976" height="680" alt="image" src="https://github.com/user-attachments/assets/812ce4df-0ce4-4455-9d9f-e8a2ba76693d" />

## Arquitetura Interna

Fluxogramas e casos de uso definidos no [Wiki](https://github.com/MisaelBM/-QuickMarket/wiki) nortearam os fluxos principais (login, navegação por mercados/menus, carrinho e checkout). Ver mais no [Wiki](https://github.com/MisaelBM/-QuickMarket/wiki).

1. **`public/index.php`** atua como front-controller, carregando autoload e roteador.
2. **`app/Routes/web.php`** registra endpoints e aponta para métodos dos controladores.
3. **`app/Request.php`** padroniza leitura de JSON, envio de respostas e `requireAuth()` por Bearer Token.
4. **`app/Database/Database.php`** gerencia a conexão PDO lendo variáveis de ambiente via `Handlers/readEnv.php`.
5. **Models** encapsulam queries por domínio; **Controllers** orquestram request → service/model → response JSON.

**Exemplo do Request (resposta JSON simplificada):**

```php
public function json($data, int $status = 200): void
{
    http_response_code($status);
    header('Content-Type: application/json');
    echo json_encode($data);
}
```

## Banco de Dados

- Conexão com atributos de erro e fetch mode configurados.
- Variáveis de ambiente esperadas: `DB_HOST`, `DB_NAME`, `DB_USER`/`DB_USERNAME`, `DB_PASS`/`DB_PASSWORD`, `DB_CHARSET`.
- Script de seed utiliza Faker para dados de desenvolvimento.

## Endpoints da API

Base URL do serviço: depende do host local (ex.: `http://localhost:8000`). Todos os retornos são `application/json`.

Rotas registradas em `app/Routes/web.php`:

### Saúde/Diagnóstico

- **`GET /`** → `{ ok: true, db: <DB_NAME> }`

### Autenticação e Sessão

- **`POST /auth/login`** → login e emissão de token
- **`GET /auth/me`** → dados do usuário autenticado
- **`POST /auth/logout`** → invalida sessão/token

### Mercados e Catálogo

- **`GET /mercados`** → mercados próximos (`MercadoController::nearby`)
- **`GET /mercados/menus?mercados_id=<id>`** → menus de um mercado
- **`GET /mercados/produtos?mercados_id=<id>&menu_id=<id>`** → produtos de um menu
- **`GET /mercados/payments?mercados_id=<id>`** → métodos de pagamento suportados
- **`GET /mercados/promotions?mercados_id=<id>`** → promoções ativas

### Carrinho

- **`GET /cart`** → obtém carrinho atual do usuário
- **`POST /cart`** → cria/substitui carrinho
- **`POST /cart/items`** → adiciona item
- **`DELETE /cart/items/remove?id=<cartItemId>`** → remove item (via query)

### Pagamentos

- **`POST /payments/execute`** → execução de pagamento (stub)

### Pedidos

- **`POST /orders`** → criação de pedido

### Avaliações

- **`GET /reviews`** → lista avaliações
- **`POST /reviews`** → cria avaliação

### Cupons

- **`GET /coupons`** → lista cupons ativos

**Notas:**

- Endpoints que exigem autenticação usam `Authorization: Bearer <token>` e, no servidor, `Request::requireAuth()` com `SessionRepository`.
- Alguns filtros são recebidos por query string (ex.: `mercados_id`, `menu_id`).

## Controladores e Modelos

### MercadoController

- **`nearby()`** → lista mercados próximos
- **`menus()`** → menus por mercado
- **`produtos()`** → produtos por menu de um mercado
- **`paymentMethods()`** → métodos de pagamento por mercado
- **`promotions()`** → promoções por mercado

**Outros controladores presentes:** `AuthController`, `CartController`, `PaymentController`, `OrderController`, `ReviewController`, `CouponController`.

**Modelos relacionados (ilustrativos):** `Mercado`, `Cart`, `Coupon`, `Review`, entre outros.

## Instalação e Execução

### Pré‑requisitos:

- PHP 8+
- MySQL 8 (com database criado)
- Composer

### Passos:

1. Configurar variáveis de ambiente (arquivo `.env` ou mecanismo suportado por `Handlers/readEnv.php`):
   - `DB_HOST`, `DB_NAME`, `DB_USER`/`DB_USERNAME`, `DB_PASS`/`DB_PASSWORD`, `DB_CHARSET`.
2. Instalar dependências do Composer (caso necessário para dev):
   ```bash
   composer dump-autoload
   ```
3. Executar seed (opcional em dev):
   ```bash
   composer run seed # ou composer run seed:fresh
   ```
4. Subir servidor embutido do PHP apontando para `public/`:
   ```bash
   php -S localhost:8000 -t public
   ```

## Exemplos de Uso

**Login:**

```bash
curl -X POST http://localhost:8000/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"secret"}'
```

**Listar mercados próximos:**

```bash
curl 'http://localhost:8000/mercados'
```

**Produtos por menu:**

```bash
curl 'http://localhost:8000/mercados/produtos?mercados_id=1&menu_id=10'
```

**Carrinho – adicionar item (autenticado):**

```bash
curl -X POST http://localhost:8000/cart/items \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"produto_id": 123, "quantidade": 2}'
```

## Boas Práticas de Segurança

- Use HTTPS em produção e armazene o token em header `Authorization`.
- Valide e sanitize inputs no nível do controlador/modelo.
- Restrinja CORS conforme necessidade do front-end.
- Isolar credenciais via variáveis de ambiente; não versioná-las.
- Trate exceções globalmente (ver `config/Exception.php`).

## Testes e Monitoramento

- Há suporte a seed com dados fakes para facilitar testes manuais.
- Recomenda-se adicionar PHPUnit para testes unitários e de integração, além de ferramentas como Sentry para monitoramento, seguindo diretrizes do [[Wiki](https://github.com/MisaelBM/-QuickMarket/wiki)](https://github.com/MisaelBM/-QuickMarket/wiki).

## Justificativas Técnicas

- PHP com roteador leve para simplicidade e velocidade inicial; possibilidade futura de migração para framework (ex.: Laravel) conforme crescimento.
- PDO por portabilidade e integração direta com MySQL.
- Estrutura modular (Controllers/Models) para clareza e manutenção.

## Referências

- **Documentação geral:** [[Wiki do QuickMarket](https://github.com/MisaelBM/-QuickMarket/wiki)](https://github.com/MisaelBM/-QuickMarket/wiki)
- **PHP PDO:** https://www.php.net/manual/en/book.pdo.php

---

**Última atualização:** 16/10/2025  
**Responsável:** Hugo Otávio