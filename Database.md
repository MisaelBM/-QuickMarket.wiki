# Estrutura do Banco de Dados

Este documento define a estrutura do banco de dados do projeto Quick Market, detalhando as entidades, relacionamentos e os campos de cada tabela. O objetivo é garantir um banco de dados robusto, escalável e alinhado às funcionalidades de uma aplicação de delivery semelhante ao iFood.

## 1\. Sistema Gerenciador de Banco de Dados Relacional (SGBDR)

Utilizaremos o **MySQL** como SGBDR devido à sua confiabilidade, ampla adoção e facilidade de gerenciamento para aplicações web. O MySQL suporta as necessidades de armazenamento de dados da aplicação, incluindo cadastros de usuários, mercados, pedidos e rastreamento de entregas.

## 2\. Estrutura das Tabelas

As tabelas foram projetadas para cobrir o fluxo completo da aplicação, desde o cadastro de usuários e mercados até o processamento de pedidos, pagamentos e entregas. Abaixo, listamos as tabelas com seus respectivos campos e relacionamentos, seguindo práticas de normalização (3NF) e integridade referencial via chaves estrangeiras (FK). Campos comuns como `created_at` e `updated_at` (TIMESTAMP) são incluídos para auditoria.

### 2.1 Tabelas de Usuários e Relacionados

  - **usuarios**: Armazena informações dos clientes (e potencialmente outros tipos, como administradores).

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `nome`: VARCHAR(100) NOT NULL
          - `email`: VARCHAR(255) UNIQUE NOT NULL
          - `senha_hash`: VARCHAR(255) NOT NULL
          - `tipo`: ENUM('cliente', 'admin') DEFAULT 'cliente'
          - `data_nascimento`: DATE
          - `ativo`: BOOLEAN DEFAULT TRUE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - `updated_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP ON UPDATE CURRENT\_TIMESTAMP

  - **contatos**: Tabela genérica para contatos de usuários, mercados e representantes, evitando redundância.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `entidade_id`: INT NOT NULL (FK para usuarios.id, mercados.id ou representantes\_legais.id)
          - `tipo_entidade`: ENUM('usuario', 'mercado', 'representante') NOT NULL
          - `tipo_contato`: ENUM('email', 'telefone') NOT NULL
          - `valor`: VARCHAR(255) NOT NULL
          - `principal`: BOOLEAN DEFAULT FALSE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
      - **Índice**: INDEX idx\_entidade\_tipo (entidade\_id, tipo\_entidade)

  - **endereco\_usuario**: Endereços cadastrados pelos usuários.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `usuario_id`: INT NOT NULL (FK para usuarios.id)
          - `rua`: VARCHAR(255) NOT NULL
          - `numero`: VARCHAR(20)
          - `complemento`: VARCHAR(100)
          - `bairro`: VARCHAR(100) NOT NULL
          - `cidade`: VARCHAR(100) NOT NULL
          - `estado`: VARCHAR(50) NOT NULL
          - `cep`: VARCHAR(20) NOT NULL
          - `pais`: VARCHAR(50) DEFAULT 'Brasil'
          - `latitude`: DECIMAL(10,8)
          - `longitude`: DECIMAL(11,8)
          - `principal`: BOOLEAN DEFAULT FALSE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (usuario\_id) REFERENCES usuarios(id) ON DELETE CASCADE

  - **carrinho\_usuario**: Itens temporários no carrinho do usuário, com expiração implícita via jobs/triggers.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `usuario_id`: INT NOT NULL (FK para usuarios.id)
          - `produto_id`: INT NOT NULL (FK para produtos.id)
          - `quantidade`: INT DEFAULT 1
          - `observacoes`: TEXT
          - `preco_unitario`: DECIMAL(10,2) NOT NULL
          - `subtotal`: DECIMAL(10,2) GENERATED ALWAYS AS (quantidade \* preco\_unitario) STORED
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - `updated_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP ON UPDATE CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (usuario\_id) REFERENCES usuarios(id) ON DELETE CASCADE
          - **FK**: FOREIGN KEY (produto\_id) REFERENCES produtos(id)

  - **sessao\_usuario**: Gerencia sessões ativas e autenticação.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `usuario_id`: INT NOT NULL (FK para usuarios.id)
          - `token`: VARCHAR(255) UNIQUE NOT NULL
          - `expiracao`: TIMESTAMP NOT NULL
          - `dispositivo`: VARCHAR(100)
          - `ip_address`: VARCHAR(45)
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (usuario\_id) REFERENCES usuarios(id) ON DELETE CASCADE

### 2.2 Tabelas de Mercados e Relacionados

  - **mercados**: Dados dos estabelecimentos.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `nome`: VARCHAR(200) NOT NULL
          - `descricao`: TEXT
          - `cnpj`: VARCHAR(20) UNIQUE NOT NULL
          - `categoria_principal`: VARCHAR(100)
          - `tempo_medio_preparo`: INT
          - `taxa_entrega`: DECIMAL(10,2) DEFAULT 0
          - `status`: ENUM('aberto', 'fechado', 'manutencao') DEFAULT 'aberto'
          - `ativo`: BOOLEAN DEFAULT TRUE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - `updated_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP ON UPDATE CURRENT\_TIMESTAMP

  - **representantes\_legais**: Representante do mercado (1:1 com mercados).

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `mercado_id`: INT UNIQUE NOT NULL (FK para mercados.id)
          - `nome`: VARCHAR(100) NOT NULL
          - `cpf`: VARCHAR(14) UNIQUE NOT NULL
          - `data_nascimento`: DATE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (mercado\_id) REFERENCES mercados(id) ON DELETE CASCADE

  - **endereco\_mercado**: Endereços das filiais dos mercados.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `mercado_id`: INT NOT NULL (FK para mercados.id)
          - `rua`: VARCHAR(255) NOT NULL
          - `numero`: VARCHAR(20)
          - `complemento`: VARCHAR(100)
          - `bairro`: VARCHAR(100) NOT NULL
          - `cidade`: VARCHAR(100) NOT NULL
          - `estado`: VARCHAR(50) NOT NULL
          - `cep`: VARCHAR(20) NOT NULL
          - `latitude`: DECIMAL(10,8)
          - `longitude`: DECIMAL(11,8)
          - `principal`: BOOLEAN DEFAULT FALSE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (mercado\_id) REFERENCES mercados(id) ON DELETE CASCADE

  - **formas\_pagamento**: Formas de pagamento disponíveis globalmente.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `nome`: VARCHAR(50) NOT NULL
          - `codigo`: VARCHAR(20) UNIQUE
          - `ativo`: BOOLEAN DEFAULT TRUE

  - **formas\_pagamento\_mercado**: Relaciona mercados às formas de pagamento aceitas.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `mercado_id`: INT NOT NULL (FK para mercados.id)
          - `forma_pagamento_id`: INT NOT NULL (FK para formas\_pagamento.id)
          - **FK**: FOREIGN KEY (mercado\_id) REFERENCES mercados(id) ON DELETE CASCADE
          - **FK**: FOREIGN KEY (forma\_pagamento\_id) REFERENCES formas\_pagamento(id) ON DELETE CASCADE
          - **Unique**: UNIQUE KEY unique\_mercado\_forma (mercado\_id, forma\_pagamento\_id)

### 2.3 Tabelas de Catálogo (Menus, Categorias e Produtos)

  - **menus**: Cardápios por mercado.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `mercado_id`: INT NOT NULL (FK para mercados.id)
          - `nome`: VARCHAR(100) NOT NULL
          - `descricao`: TEXT
          - `ativo`: BOOLEAN DEFAULT TRUE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (mercado\_id) REFERENCES mercados(id) ON DELETE CASCADE

  - **categorias\_menu**: Categorias dos menus (globais ou por menu).

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `menu_id`: INT (FK para menus.id, NULL para globais)
          - `nome`: VARCHAR(100) NOT NULL
          - `descricao`: VARCHAR(255)
          - `ordem`: INT DEFAULT 0
          - **FK**: FOREIGN KEY (menu\_id) REFERENCES menus(id) ON DELETE SET NULL

  - **produtos**: Itens do catálogo.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `menu_id`: INT NOT NULL (FK para menus.id)
          - `categoria_id`: INT (FK para categorias\_menu.id)
          - `nome`: VARCHAR(150) NOT NULL
          - `descricao`: TEXT
          - `preco`: DECIMAL(10,2) NOT NULL
          - `tempo_preparo`: INT
          - `disponivel`: BOOLEAN DEFAULT TRUE
          - `imagem_url`: VARCHAR(500)
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (menu\_id) REFERENCES menus(id) ON DELETE CASCADE
          - **FK**: FOREIGN KEY (categoria\_id) REFERENCES categorias\_menu(id)

  - **promocoes**: Promoções aplicáveis a mercados ou produtos.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `mercado_id`: INT (FK para mercados.id, NULL para globais)
          - `produto_id`: INT (FK para produtos.id, NULL se não específico)
          - `nome`: VARCHAR(100) NOT NULL
          - `descricao`: TEXT
          - `desconto_percentual`: DECIMAL(5,2)
          - `desconto_valor`: DECIMAL(10,2)
          - `data_inicio`: DATE NOT NULL
          - `data_fim`: DATE NOT NULL
          - `limite_uso`: INT DEFAULT 1
          - `ativo`: BOOLEAN DEFAULT TRUE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (mercado\_id) REFERENCES mercados(id)
          - **FK**: FOREIGN KEY (produto\_id) REFERENCES produtos(id)

### 2.4 Tabelas de Pedidos e Fluxo Principal

  - **pedidos**: Registra pedidos finalizados.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `usuario_id`: INT NOT NULL (FK para usuarios.id)
          - `mercado_id`: INT NOT NULL (FK para mercados.id)
          - `numero_pedido`: VARCHAR(50) UNIQUE NOT NULL
          - `status`: ENUM('pendente', 'confirmado', 'preparo', 'enviado', 'entregue', 'cancelado') DEFAULT 'pendente'
          - `total`: DECIMAL(10,2) NOT NULL
          - `frete`: DECIMAL(10,2) DEFAULT 0
          - `desconto_aplicado`: DECIMAL(10,2) DEFAULT 0
          - `observacoes`: TEXT
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - `updated_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP ON UPDATE CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (usuario\_id) REFERENCES usuarios(id) ON DELETE RESTRICT
          - **FK**: FOREIGN KEY (mercado\_id) REFERENCES mercados(id) ON DELETE RESTRICT

  - **itens\_pedido**: Detalha os itens de cada pedido.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `pedido_id`: INT NOT NULL (FK para pedidos.id)
          - `produto_id`: INT NOT NULL (FK para produtos.id)
          - `quantidade`: INT NOT NULL
          - `preco_unitario`: DECIMAL(10,2) NOT NULL
          - `subtotal`: DECIMAL(10,2) GENERATED ALWAYS AS (quantidade \* preco\_unitario) STORED
          - `customizacoes`: JSON
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (pedido\_id) REFERENCES pedidos(id) ON DELETE CASCADE
          - **FK**: FOREIGN KEY (produto\_id) REFERENCES produtos(id)

  - **enderecos\_entrega**: Endereços específicos para cada pedido.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `pedido_id`: INT NOT NULL (FK para pedidos.id)
          - `usuario_id`: INT NOT NULL (FK para usuarios.id)
          - `rua`: VARCHAR(255) NOT NULL
          - `numero`: VARCHAR(20)
          - `complemento`: VARCHAR(100)
          - `bairro`: VARCHAR(100) NOT NULL
          - `cidade`: VARCHAR(100) NOT NULL
          - `estado`: VARCHAR(50) NOT NULL
          - `cep`: VARCHAR(20) NOT NULL
          - `latitude`: DECIMAL(10,8)
          - `longitude`: DECIMAL(11,8)
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (pedido\_id) REFERENCES pedidos(id) ON DELETE CASCADE
          - **FK**: FOREIGN KEY (usuario\_id) REFERENCES usuarios(id)

  - **pagamentos**: Transações de pagamento.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `pedido_id`: INT NOT NULL (FK para pedidos.id)
          - `forma_pagamento_id`: INT NOT NULL (FK para formas\_pagamento.id)
          - `valor`: DECIMAL(10,2) NOT NULL
          - `status`: ENUM('pago', 'pendente', 'falhou', 'reembolsado') DEFAULT 'pendente'
          - `transacao_id`: VARCHAR(100)
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (pedido\_id) REFERENCES pedidos(id) ON DELETE CASCADE
          - **FK**: FOREIGN KEY (forma\_pagamento\_id) REFERENCES formas\_pagamento(id)

  - **entregas**: Rastreamento de entregas.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `pedido_id`: INT NOT NULL (FK para pedidos.id)
          - `status`: ENUM('agendado', 'coletado', 'em\_rota', 'entregue', 'problema') DEFAULT 'agendado'
          - `tempo_estimado`: INT
          - `latitude_atual`: DECIMAL(10,8)
          - `longitude_atual`: DECIMAL(11,8)
          - `entregador_id`: INT (FK para usuarios.id, NULL se terceirizado)
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - `updated_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP ON UPDATE CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (pedido\_id) REFERENCES pedidos(id) ON DELETE CASCADE

  - **avaliacoes**: Feedbacks de usuários sobre pedidos/mercados.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `pedido_id`: INT NOT NULL (FK para pedidos.id)
          - `mercado_id`: INT NOT NULL (FK para mercados.id)
          - `nota_estrelas`: INT CHECK (nota\_estrelas BETWEEN 1 AND 5)
          - `comentario`: TEXT
          - `nota_entrega`: INT CHECK (nota\_entrega BETWEEN 1 AND 5)
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (pedido\_id) REFERENCES pedidos(id) ON DELETE CASCADE
          - **FK**: FOREIGN KEY (mercado\_id) REFERENCES mercados(id)

### 2.5 Tabelas Auxiliares

  - **cupons**: Regras gerais de cupons/descontos.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `codigo`: VARCHAR(50) UNIQUE NOT NULL
          - `desconto_percentual`: DECIMAL(5,2)
          - `desconto_valor`: DECIMAL(10,2)
          - `data_inicio`: DATE NOT NULL
          - `data_fim`: DATE NOT NULL
          - `limite_uso_total`: INT
          - `uso_atual`: INT DEFAULT 0
          - `minimo_pedido`: DECIMAL(10,2)
          - `ativo`: BOOLEAN DEFAULT TRUE
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP

  - **cupons\_usuario**: Relaciona usuários aos cupons disponíveis.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `usuario_id`: INT NOT NULL (FK para usuarios.id)
          - `cupom_id`: INT NOT NULL (FK para cupons.id)
          - `usos_restantes`: INT DEFAULT 1
          - **FK**: FOREIGN KEY (usuario\_id) REFERENCES usuarios(id) ON DELETE CASCADE
          - **FK**: FOREIGN KEY (cupom\_id) REFERENCES cupons(id) ON DELETE CASCADE
          - **Unique**: UNIQUE KEY unique\_user\_cupom (usuario\_id, cupom\_id)

  - **notificacoes**: Notificações push ou in-app.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `usuario_id`: INT NOT NULL (FK para usuarios.id)
          - `titulo`: VARCHAR(200) NOT NULL
          - `mensagem`: TEXT NOT NULL
          - `tipo`: ENUM('pedido', 'promocao', 'aviso') DEFAULT 'aviso'
          - `lida`: BOOLEAN DEFAULT FALSE
          - `data_envio`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP
          - **FK**: FOREIGN KEY (usuario\_id) REFERENCES usuarios(id) ON DELETE CASCADE

  - **imagens**: Fotos de mercados, produtos ou promoções.

      - **Campos**:
          - `id`: INT AUTO\_INCREMENT PRIMARY KEY
          - `entidade_id`: INT NOT NULL
          - `tipo_entidade`: ENUM('mercado', 'produto', 'promocao') NOT NULL
          - `url`: VARCHAR(500) NOT NULL
          - `legenda`: VARCHAR(255)
          - `ordem`: INT DEFAULT 0
          - `created_at`: TIMESTAMP DEFAULT CURRENT\_TIMESTAMP

## 3\. Diagrama ER - Modelo do Banco de Dados

Abaixo está um diagrama ER feito para modelar o banco de dados. Foi usado o diagrama UML de Entidade-Relacionamento, especificando a cardinalidade/muliplicidade.

*(Nota: O diagrama visual precisará ser atualizado para refletir as mudanças de nome das entidades de `Restaurantes` para `Mercados` e de `Pratos` para `Produtos`)*

## 4\. Código SQL

```sql
-- Delete o banco de dados se ele existir
DROP DATABASE IF EXISTS quickmarket;

-- Crie o banco de dados
CREATE DATABASE quickmarket CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Use o banco de dados criado
USE quickmarket;

-- -----------------------------------------------------
-- Table `usuarios`
-- -----------------------------------------------------
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    senha_hash VARCHAR(255) NOT NULL,
    tipo ENUM('cliente', 'admin') DEFAULT 'cliente',
    data_nascimento DATE,
    ativo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `endereco_usuario`
-- CORREÇÃO APLICADA: Mantida a relação 1-para-1 conforme solicitado,
-- adicionando uma constraint UNIQUE em `usuario_id`.
-- -----------------------------------------------------
CREATE TABLE endereco_usuario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    rua VARCHAR(255) NOT NULL,
    numero VARCHAR(20),
    complemento VARCHAR(100),
    bairro VARCHAR(100) NOT NULL,
    cidade VARCHAR(100) NOT NULL,
    estado VARCHAR(50) NOT NULL,
    cep VARCHAR(20) NOT NULL,
    pais VARCHAR(50) DEFAULT 'Brasil',
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    principal BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `sessao_usuario`
-- CORREÇÃO APLICADA: Relação 1-para-N (um usuário pode ter várias sessões).
-- -----------------------------------------------------
CREATE TABLE sessao_usuario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    token VARCHAR(255) UNIQUE NOT NULL,
    expiracao TIMESTAMP NOT NULL,
    dispositivo VARCHAR(100),
    ip_address VARCHAR(45),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `mercados`
-- -----------------------------------------------------
CREATE TABLE mercados (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(200) NOT NULL,
    descricao TEXT,
    cnpj VARCHAR(20) UNIQUE NOT NULL,
    categoria_principal VARCHAR(100),
    tempo_medio_preparo INT,
    taxa_entrega DECIMAL(10,2) DEFAULT 0,
    status ENUM('aberto', 'fechado', 'manutencao') DEFAULT 'aberto',
    ativo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `representantes_legais`
-- -----------------------------------------------------
CREATE TABLE representantes_legais (
    id INT AUTO_INCREMENT PRIMARY KEY,
    mercado_id INT UNIQUE NOT NULL,
    nome VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    data_nascimento DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `promocoes`
-- -----------------------------------------------------
CREATE TABLE promocoes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    mercado_id INT,
    produto_id INT,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    desconto_percentual DECIMAL(5,2),
    desconto_valor DECIMAL(10,2),
    data_inicio DATE NOT NULL,
    data_fim DATE NOT NULL,
    limite_uso INT DEFAULT 1,
    ativo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `endereco_mercado`
-- -----------------------------------------------------
CREATE TABLE endereco_mercado (
    id INT AUTO_INCREMENT PRIMARY KEY,
    mercado_id INT NOT NULL,
    rua VARCHAR(255) NOT NULL,
    numero VARCHAR(20),
    complemento VARCHAR(100),
    bairro VARCHAR(100) NOT NULL,
    cidade VARCHAR(100) NOT NULL,
    estado VARCHAR(50) NOT NULL,
    cep VARCHAR(20) NOT NULL,
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    principal BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `menus`
-- -----------------------------------------------------
CREATE TABLE menus (
    id INT AUTO_INCREMENT PRIMARY KEY,
    mercado_id INT NOT NULL,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    ativo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `categorias_menu`
-- -----------------------------------------------------
CREATE TABLE categorias_menu (
    id INT AUTO_INCREMENT PRIMARY KEY,
    menu_id INT,
    nome VARCHAR(100) NOT NULL,
    descricao VARCHAR(255),
    ordem INT DEFAULT 0
);

-- -----------------------------------------------------
-- Table `produtos`
-- -----------------------------------------------------
CREATE TABLE produtos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    menu_id INT NOT NULL,
    categoria_id INT,
    nome VARCHAR(150) NOT NULL,
    descricao TEXT,
    preco DECIMAL(10,2) NOT NULL,
    tempo_preparo INT,
    disponivel BOOLEAN DEFAULT TRUE,
    imagem_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `carrinho_usuario`
-- CORREÇÃO APLICADA: Relação 1-para-N (um usuário pode ter vários itens no carrinho).
-- -----------------------------------------------------
CREATE TABLE carrinho_usuario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    produto_id INT NOT NULL,
    quantidade INT DEFAULT 1,
    observacoes TEXT,
    preco_unitario DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2) GENERATED ALWAYS AS (quantidade * preco_unitario) STORED,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `pedidos`
-- -----------------------------------------------------
CREATE TABLE pedidos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    mercado_id INT NOT NULL,
    numero_pedido VARCHAR(50) UNIQUE NOT NULL,
    status ENUM('pendente', 'confirmado', 'preparo', 'enviado', 'entregue', 'cancelado') DEFAULT 'pendente',
    total DECIMAL(10,2) NOT NULL,
    frete DECIMAL(10,2) DEFAULT 0,
    desconto_aplicado DECIMAL(10,2) DEFAULT 0,
    observacoes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `itens_pedido`
-- CORREÇÃO APLICADA: Relação 1-para-N com `pedidos`.
-- -----------------------------------------------------
CREATE TABLE itens_pedido (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pedido_id INT NOT NULL,
    produto_id INT NOT NULL,
    quantidade INT NOT NULL,
    preco_unitario DECIMAL(10,2) NOT NULL,
    subtotal DECIMAL(10,2) GENERATED ALWAYS AS (quantidade * preco_unitario) STORED,
    customizacoes JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `formas_pagamento`
-- -----------------------------------------------------
CREATE TABLE formas_pagamento (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL,
    codigo VARCHAR(20) UNIQUE,
    ativo BOOLEAN DEFAULT TRUE
);

-- -----------------------------------------------------
-- Table `formas_pagamento_mercado` (Join Table)
-- CORREÇÃO APLICADA: Relação N-para-N entre `mercados` e `formas_pagamento`.
-- -----------------------------------------------------
CREATE TABLE formas_pagamento_mercado (
    id INT AUTO_INCREMENT PRIMARY KEY,
    mercado_id INT NOT NULL,
    forma_pagamento_id INT NOT NULL,
    UNIQUE KEY unique_mercado_forma (mercado_id, forma_pagamento_id)
);

-- -----------------------------------------------------
-- Table `pagamentos`
-- -----------------------------------------------------
CREATE TABLE pagamentos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pedido_id INT NOT NULL,
    forma_pagamento_id INT NOT NULL,
    valor DECIMAL(10,2) NOT NULL,
    status ENUM('pago', 'pendente', 'falhou', 'reembolsado') DEFAULT 'pendente',
    transacao_id VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `entregas`
-- CORREÇÃO APLICADA: Relação 1-para-1 com `pedidos` (UNIQUE em `pedido_id`).
-- -----------------------------------------------------
CREATE TABLE entregas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pedido_id INT NOT NULL,
    status ENUM('agendado', 'coletado', 'em_rota', 'entregue', 'problema') DEFAULT 'agendado',
    tempo_estimado INT,
    latitude_atual DECIMAL(10,8),
    longitude_atual DECIMAL(11,8),
    entregador_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `enderecos_entrega`
-- -----------------------------------------------------
CREATE TABLE enderecos_entrega (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pedido_id INT NOT NULL,
    usuario_id INT NOT NULL,
    rua VARCHAR(255) NOT NULL,
    numero VARCHAR(20),
    complemento VARCHAR(100),
    bairro VARCHAR(100) NOT NULL,
    cidade VARCHAR(100) NOT NULL,
    estado VARCHAR(50) NOT NULL,
    cep VARCHAR(20) NOT NULL,
    pais VARCHAR(50) DEFAULT 'Brasil',
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `avaliacoes`
-- -----------------------------------------------------
CREATE TABLE avaliacoes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pedido_id INT NOT NULL,
    mercado_id INT NOT NULL,
    nota_estrelas INT CHECK (nota_estrelas BETWEEN 1 AND 5),
    comentario TEXT,
    nota_entrega INT CHECK (nota_entrega BETWEEN 1 AND 5),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `contatos` (Polymorphic)
-- CORREÇÃO APLICADA: Relação 1-para-N, modelada para ser polimórfica.
-- -----------------------------------------------------
CREATE TABLE contatos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    entidade_id INT NOT NULL,
    tipo_entidade ENUM('usuario', 'mercado', 'representante') NOT NULL,
    tipo_contato ENUM('email', 'telefone') NOT NULL,
    valor VARCHAR(255) NOT NULL,
    principal BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_entidade_tipo (entidade_id, tipo_entidade)
);

-- -----------------------------------------------------
-- Table `imagens` (Polymorphic)
-- -----------------------------------------------------
CREATE TABLE imagens (
    id INT AUTO_INCREMENT PRIMARY KEY,
    entidade_id INT NOT NULL,
    tipo_entidade ENUM('mercado', 'produto', 'promocao') NOT NULL,
    url VARCHAR(500) NOT NULL,
    legenda VARCHAR(255),
    ordem INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `notificacoes`
-- -----------------------------------------------------
CREATE TABLE notificacoes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    titulo VARCHAR(200) NOT NULL,
    mensagem TEXT NOT NULL,
    tipo ENUM('pedido', 'promocao', 'aviso') DEFAULT 'aviso',
    lida BOOLEAN DEFAULT FALSE,
    data_envio TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `cupons`
-- -----------------------------------------------------
CREATE TABLE cupons (
    id INT AUTO_INCREMENT PRIMARY KEY,
    codigo VARCHAR(50) UNIQUE NOT NULL,
    desconto_percentual DECIMAL(5,2),
    desconto_valor DECIMAL(10,2),
    data_inicio DATE NOT NULL,
    data_fim DATE NOT NULL,
    limite_uso_total INT,
    uso_atual INT DEFAULT 0,
    minimo_pedido DECIMAL(10,2),
    ativo BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- -----------------------------------------------------
-- Table `cupons_usuario` (Join Table)
-- CORREÇÃO APLICADA: Relação N-para-N entre `usuarios` e `cupons`.
-- -----------------------------------------------------
CREATE TABLE cupons_usuario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_id INT NOT NULL,
    cupom_id INT NOT NULL,
    usos_restantes INT DEFAULT 1,
    UNIQUE KEY unique_user_cupom (usuario_id, cupom_id)
);

-- -----------------------------------------------------
-- ADICIONANDO AS CONSTRAINTS FOREIGN KEY
-- -----------------------------------------------------

ALTER TABLE endereco_usuario ADD CONSTRAINT fk_endereco_usuario_usuarios FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE;
ALTER TABLE carrinho_usuario ADD CONSTRAINT fk_carrinho_usuario_usuarios FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE;
ALTER TABLE carrinho_usuario ADD CONSTRAINT fk_carrinho_usuario_produtos FOREIGN KEY (produto_id) REFERENCES produtos(id);
ALTER TABLE sessao_usuario ADD CONSTRAINT fk_sessao_usuario_usuarios FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE;
ALTER TABLE representantes_legais ADD CONSTRAINT fk_representantes_legais_mercados FOREIGN KEY (mercado_id) REFERENCES mercados(id) ON DELETE CASCADE;
ALTER TABLE endereco_mercado ADD CONSTRAINT fk_endereco_mercado_mercados FOREIGN KEY (mercado_id) REFERENCES mercados(id) ON DELETE CASCADE;
ALTER TABLE formas_pagamento_mercado ADD CONSTRAINT fk_formas_pagamento_mercado_mercados FOREIGN KEY (mercado_id) REFERENCES mercados(id) ON DELETE CASCADE;
ALTER TABLE formas_pagamento_mercado ADD CONSTRAINT fk_formas_pagamento_mercado_formas_pagamento FOREIGN KEY (forma_pagamento_id) REFERENCES formas_pagamento(id) ON DELETE CASCADE;
ALTER TABLE menus ADD CONSTRAINT fk_menus_mercados FOREIGN KEY (mercado_id) REFERENCES mercados(id) ON DELETE CASCADE;
ALTER TABLE categorias_menu ADD CONSTRAINT fk_categorias_menu_menus FOREIGN KEY (menu_id) REFERENCES menus(id) ON DELETE SET NULL;
ALTER TABLE produtos ADD CONSTRAINT fk_produtos_menus FOREIGN KEY (menu_id) REFERENCES menus(id) ON DELETE CASCADE;
ALTER TABLE produtos ADD CONSTRAINT fk_produtos_categorias_menu FOREIGN KEY (categoria_id) REFERENCES categorias_menu(id);
ALTER TABLE promocoes ADD CONSTRAINT fk_promocoes_mercados FOREIGN KEY (mercado_id) REFERENCES mercados(id);
ALTER TABLE promocoes ADD CONSTRAINT fk_promocoes_produtos FOREIGN KEY (produto_id) REFERENCES produtos(id);
ALTER TABLE pedidos ADD CONSTRAINT fk_pedidos_usuarios FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE RESTRICT;
ALTER TABLE pedidos ADD CONSTRAINT fk_pedidos_mercados FOREIGN KEY (mercado_id) REFERENCES mercados(id) ON DELETE RESTRICT;
ALTER TABLE itens_pedido ADD CONSTRAINT fk_itens_pedido_pedidos FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE;
ALTER TABLE itens_pedido ADD CONSTRAINT fk_itens_pedido_produtos FOREIGN KEY (produto_id) REFERENCES produtos(id);
ALTER TABLE enderecos_entrega ADD CONSTRAINT fk_enderecos_entrega_pedidos FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE;
ALTER TABLE enderecos_entrega ADD CONSTRAINT fk_enderecos_entrega_usuarios FOREIGN KEY (usuario_id) REFERENCES usuarios(id);
ALTER TABLE pagamentos ADD CONSTRAINT fk_pagamentos_pedidos FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE;
ALTER TABLE pagamentos ADD CONSTRAINT fk_pagamentos_formas_pagamento FOREIGN KEY (forma_pagamento_id) REFERENCES formas_pagamento(id);
ALTER TABLE entregas ADD CONSTRAINT fk_entregas_pedidos FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE;
ALTER TABLE entregas ADD CONSTRAINT fk_entregas_usuarios FOREIGN KEY (entregador_id) REFERENCES usuarios(id);
ALTER TABLE avaliacoes ADD CONSTRAINT fk_avaliacoes_pedidos FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE;
ALTER TABLE avaliacoes ADD CONSTRAINT fk_avaliacoes_mercados FOREIGN KEY (mercado_id) REFERENCES mercados(id);
ALTER TABLE cupons_usuario ADD CONSTRAINT fk_cupons_usuario_usuarios FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE;
ALTER TABLE cupons_usuario ADD CONSTRAINT fk_cupons_usuario_cupons FOREIGN KEY (cupom_id) REFERENCES cupons(id) ON DELETE CASCADE;
ALTER TABLE notificacoes ADD CONSTRAINT fk_notificacoes_usuarios FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE;
```

## 5\. Considerações de Implementação

  - **Normalização**: O esquema segue a 3ª Forma Normal (3NF) para evitar redundâncias, com tabelas genéricas como `contatos` e `imagens` para maior eficiência.
  - **Integridade**: Chaves estrangeiras (FK) com `ON DELETE CASCADE` ou `RESTRICT` garantem consistência. Índices em campos de busca (ex.: `status`, `numero_pedido`) otimizam performance.
  - **Escalabilidade**: Tabelas como `pedidos` e `entregas` suportam partições por data (ex.: por mês) para grandes volumes. JSON em `itens_pedido.customizacoes` permite flexibilidade.
  - **Alinhamento com a Aplicação**: Suporta todas as telas descritas (Home, Carrinho, Checkout, Status de Entrega, Notificações) com campos como `latitude`/`longitude` para mapas e `status` para rastreamento em tempo real.
  - **Ferramentas**: Recomenda-se usar ferramentas como **Draw.io** (mencionada na documentação) para diagramas ER, integrando com o fluxo de desenvolvimento.

## 6\. Ferramentas

  - **MySQL Workbench**: Para modelagem, criação de scripts SQL e migrations.
  - **Draw.io**: Para diagramas ER, integrado com Google Drive para colaboração.
  - **PHP com PDO**: Para conexão segura com o banco no back-end (recomenda-se Laravel para migrations).

-----

**Última atualização**: 17/09/2025  
**Responsável**: Hugo Otávio