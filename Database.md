# Estrutura do Banco de Dados

Este documento define a estrutura do banco de dados do projeto Quick Market, detalhando as entidades, relacionamentos e os campos de cada tabela. O objetivo é garantir um banco de dados robusto, escalável e alinhado às funcionalidades de uma aplicação de delivery semelhante ao iFood.

## 1. Sistema Gerenciador de Banco de Dados Relacional (SGBDR)

Utilizaremos o **MySQL** como SGBDR devido à sua confiabilidade, ampla adoção e facilidade de gerenciamento para aplicações web. O MySQL suporta as necessidades de armazenamento de dados da aplicação, incluindo cadastros de usuários, restaurantes, pedidos e rastreamento de entregas.

## 2. Estrutura das Tabelas

As tabelas foram projetadas para cobrir o fluxo completo da aplicação, desde o cadastro de usuários e restaurantes até o processamento de pedidos, pagamentos e entregas. Abaixo, listamos as tabelas com seus respectivos campos e relacionamentos, seguindo práticas de normalização (3NF) e integridade referencial via chaves estrangeiras (FK). Campos comuns como `created_at` e `updated_at` (TIMESTAMP) são incluídos para auditoria.

### 2.1 Tabelas de Usuários e Relacionados

- **usuarios**: Armazena informações dos clientes (e potencialmente outros tipos, como administradores).
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `nome`: VARCHAR(100) NOT NULL
    - `email`: VARCHAR(255) UNIQUE NOT NULL
    - `senha_hash`: VARCHAR(255) NOT NULL
    - `tipo`: ENUM('cliente', 'admin') DEFAULT 'cliente'
    - `data_nascimento`: DATE
    - `ativo`: BOOLEAN DEFAULT TRUE
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - `updated_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP

- **contatos**: Tabela genérica para contatos de usuários, restaurantes e representantes, evitando redundância.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `entidade_id`: INT NOT NULL (FK para usuarios.id, restaurantes.id ou representantes_legais.id)
    - `tipo_entidade`: ENUM('usuario', 'restaurante', 'representante') NOT NULL
    - `tipo_contato`: ENUM('email', 'telefone') NOT NULL
    - `valor`: VARCHAR(255) NOT NULL
    - `principal`: BOOLEAN DEFAULT FALSE
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  - **Índice**: INDEX idx_entidade_tipo (entidade_id, tipo_entidade)

- **endereco_usuario**: Endereços cadastrados pelos usuários.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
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
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE

- **carrinho_usuario**: Itens temporários no carrinho do usuário, com expiração implícita via jobs/triggers.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `usuario_id`: INT NOT NULL (FK para usuarios.id)
    - `prato_id`: INT NOT NULL (FK para pratos.id)
    - `quantidade`: INT DEFAULT 1
    - `observacoes`: TEXT
    - `preco_unitario`: DECIMAL(10,2) NOT NULL
    - `subtotal`: DECIMAL(10,2) GENERATED ALWAYS AS (quantidade * preco_unitario) STORED
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - `updated_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE
    - **FK**: FOREIGN KEY (prato_id) REFERENCES pratos(id)

- **sessao_usuario**: Gerencia sessões ativas e autenticação.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `usuario_id`: INT NOT NULL (FK para usuarios.id)
    - `token`: VARCHAR(255) UNIQUE NOT NULL
    - `expiracao`: TIMESTAMP NOT NULL
    - `dispositivo`: VARCHAR(100)
    - `ip_address`: VARCHAR(45)
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE

### 2.2 Tabelas de Restaurantes e Relacionados

- **restaurantes**: Dados dos estabelecimentos.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `nome`: VARCHAR(200) NOT NULL
    - `descricao`: TEXT
    - `cnpj`: VARCHAR(20) UNIQUE NOT NULL
    - `categoria_principal`: VARCHAR(100)
    - `tempo_medio_preparo`: INT
    - `taxa_entrega`: DECIMAL(10,2) DEFAULT 0
    - `status`: ENUM('aberto', 'fechado', 'manutencao') DEFAULT 'aberto'
    - `ativo`: BOOLEAN DEFAULT TRUE
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - `updated_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP

- **representantes_legais**: Representante do restaurante (1:1 com restaurantes).
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `restaurante_id`: INT UNIQUE NOT NULL (FK para restaurantes.id)
    - `nome`: VARCHAR(100) NOT NULL
    - `cpf`: VARCHAR(14) UNIQUE NOT NULL
    - `data_nascimento`: DATE
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (restaurante_id) REFERENCES restaurantes(id) ON DELETE CASCADE

- **endereco_restaurante**: Endereços das filiais dos restaurantes.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `restaurante_id`: INT NOT NULL (FK para restaurantes.id)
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
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (restaurante_id) REFERENCES restaurantes(id) ON DELETE CASCADE

- **formas_pagamento**: Formas de pagamento disponíveis globalmente.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `nome`: VARCHAR(50) NOT NULL
    - `codigo`: VARCHAR(20) UNIQUE
    - `ativo`: BOOLEAN DEFAULT TRUE

- **formas_pagamento_restaurante**: Relaciona restaurantes às formas de pagamento aceitas.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `restaurante_id`: INT NOT NULL (FK para restaurantes.id)
    - `forma_pagamento_id`: INT NOT NULL (FK para formas_pagamento.id)
    - **FK**: FOREIGN KEY (restaurante_id) REFERENCES restaurantes(id) ON DELETE CASCADE
    - **FK**: FOREIGN KEY (forma_pagamento_id) REFERENCES formas_pagamento(id) ON DELETE CASCADE
    - **Unique**: UNIQUE KEY unique_rest_forma (restaurante_id, forma_pagamento_id)

### 2.3 Tabelas de Catálogo (Menus, Categorias e Pratos)

- **menus**: Cardápios por restaurante.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `restaurante_id`: INT NOT NULL (FK para restaurantes.id)
    - `nome`: VARCHAR(100) NOT NULL
    - `descricao`: TEXT
    - `ativo`: BOOLEAN DEFAULT TRUE
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (restaurante_id) REFERENCES restaurantes(id) ON DELETE CASCADE

- **categorias_menu**: Categorias dos menus (globais ou por menu).
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `menu_id`: INT (FK para menus.id, NULL para globais)
    - `nome`: VARCHAR(100) NOT NULL
    - `descricao`: VARCHAR(255)
    - `ordem`: INT DEFAULT 0
    - **FK**: FOREIGN KEY (menu_id) REFERENCES menus(id) ON DELETE SET NULL

- **pratos**: Itens do cardápio.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `menu_id`: INT NOT NULL (FK para menus.id)
    - `categoria_id`: INT (FK para categorias_menu.id)
    - `nome`: VARCHAR(150) NOT NULL
    - `descricao`: TEXT
    - `preco`: DECIMAL(10,2) NOT NULL
    - `tempo_preparo`: INT
    - `disponivel`: BOOLEAN DEFAULT TRUE
    - `imagem_url`: VARCHAR(500)
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (menu_id) REFERENCES menus(id) ON DELETE CASCADE
    - **FK**: FOREIGN KEY (categoria_id) REFERENCES categorias_menu(id)

- **promocoes**: Promoções aplicáveis a restaurantes ou pratos.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `restaurante_id`: INT (FK para restaurantes.id, NULL para globais)
    - `prato_id`: INT (FK para pratos.id, NULL se não específico)
    - `nome`: VARCHAR(100) NOT NULL
    - `descricao`: TEXT
    - `desconto_percentual`: DECIMAL(5,2)
    - `desconto_valor`: DECIMAL(10,2)
    - `data_inicio`: DATE NOT NULL
    - `data_fim`: DATE NOT NULL
    - `limite_uso`: INT DEFAULT 1
    - `ativo`: BOOLEAN DEFAULT TRUE
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (restaurante_id) REFERENCES restaurantes(id)
    - **FK**: FOREIGN KEY (prato_id) REFERENCES pratos(id)

### 2.4 Tabelas de Pedidos e Fluxo Principal

- **pedidos**: Registra pedidos finalizados.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `usuario_id`: INT NOT NULL (FK para usuarios.id)
    - `restaurante_id`: INT NOT NULL (FK para restaurantes.id)
    - `numero_pedido`: VARCHAR(50) UNIQUE NOT NULL
    - `status`: ENUM('pendente', 'confirmado', 'preparo', 'enviado', 'entregue', 'cancelado') DEFAULT 'pendente'
    - `total`: DECIMAL(10,2) NOT NULL
    - `frete`: DECIMAL(10,2) DEFAULT 0
    - `desconto_aplicado`: DECIMAL(10,2) DEFAULT 0
    - `observacoes`: TEXT
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - `updated_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE RESTRICT
    - **FK**: FOREIGN KEY (restaurante_id) REFERENCES restaurantes(id) ON DELETE RESTRICT

- **itens_pedido**: Detalha os itens de cada pedido.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `pedido_id`: INT NOT NULL (FK para pedidos.id)
    - `prato_id`: INT NOT NULL (FK para pratos.id)
    - `quantidade`: INT NOT NULL
    - `preco_unitario`: DECIMAL(10,2) NOT NULL
    - `subtotal`: DECIMAL(10,2) GENERATED ALWAYS AS (quantidade * preco_unitario) STORED
    - `customizacoes`: JSON
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE
    - **FK**: FOREIGN KEY (prato_id) REFERENCES pratos(id)

- **enderecos_entrega**: Endereços específicos para cada pedido.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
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
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE
    - **FK**: FOREIGN KEY (usuario_id) REFERENCES usuarios(id)

- **pagamentos**: Transações de pagamento.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `pedido_id`: INT NOT NULL (FK para pedidos.id)
    - `forma_pagamento_id`: INT NOT NULL (FK para formas_pagamento.id)
    - `valor`: DECIMAL(10,2) NOT NULL
    - `status`: ENUM('pago', 'pendente', 'falhou', 'reembolsado') DEFAULT 'pendente'
    - `transacao_id`: VARCHAR(100)
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE
    - **FK**: FOREIGN KEY (forma_pagamento_id) REFERENCES formas_pagamento(id)

- **entregas**: Rastreamento de entregas.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `pedido_id`: INT NOT NULL (FK para pedidos.id)
    - `status`: ENUM('agendado', 'coletado', 'em_rota', 'entregue', 'problema') DEFAULT 'agendado'
    - `tempo_estimado`: INT
    - `latitude_atual`: DECIMAL(10,8)
    - `longitude_atual`: DECIMAL(11,8)
    - `entregador_id`: INT (FK para usuarios.id, NULL se terceirizado)
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - `updated_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE

- **avaliacoes**: Feedbacks de usuários sobre pedidos/restaurantes.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `pedido_id`: INT NOT NULL (FK para pedidos.id)
    - `restaurante_id`: INT NOT NULL (FK para restaurantes.id)
    - `nota_estrelas`: INT CHECK (nota_estrelas BETWEEN 1 AND 5)
    - `comentario`: TEXT
    - `nota_entrega`: INT CHECK (nota_entrega BETWEEN 1 AND 5)
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (pedido_id) REFERENCES pedidos(id) ON DELETE CASCADE
    - **FK**: FOREIGN KEY (restaurante_id) REFERENCES restaurantes(id)

### 2.5 Tabelas Auxiliares

- **cupons**: Regras gerais de cupons/descontos.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `codigo`: VARCHAR(50) UNIQUE NOT NULL
    - `desconto_percentual`: DECIMAL(5,2)
    - `desconto_valor`: DECIMAL(10,2)
    - `data_inicio`: DATE NOT NULL
    - `data_fim`: DATE NOT NULL
    - `limite_uso_total`: INT
    - `uso_atual`: INT DEFAULT 0
    - `minimo_pedido`: DECIMAL(10,2)
    - `ativo`: BOOLEAN DEFAULT TRUE
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP

- **cupons_usuario**: Relaciona usuários aos cupons disponíveis.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `usuario_id`: INT NOT NULL (FK para usuarios.id)
    - `cupom_id`: INT NOT NULL (FK para cupons.id)
    - `usos_restantes`: INT DEFAULT 1
    - **FK**: FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE
    - **FK**: FOREIGN KEY (cupom_id) REFERENCES cupons(id) ON DELETE CASCADE
    - **Unique**: UNIQUE KEY unique_user_cupom (usuario_id, cupom_id)

- **notificacoes**: Notificações push ou in-app.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `usuario_id`: INT NOT NULL (FK para usuarios.id)
    - `titulo`: VARCHAR(200) NOT NULL
    - `mensagem`: TEXT NOT NULL
    - `tipo`: ENUM('pedido', 'promocao', 'aviso') DEFAULT 'aviso'
    - `lida`: BOOLEAN DEFAULT FALSE
    - `data_envio`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    - **FK**: FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE

- **imagens**: Fotos de restaurantes, pratos ou promoções.
  - **Campos**:
    - `id`: INT AUTO_INCREMENT PRIMARY KEY
    - `entidade_id`: INT NOT NULL
    - `tipo_entidade`: ENUM('restaurante', 'prato', 'promocao') NOT NULL
    - `url`: VARCHAR(500) NOT NULL
    - `legenda`: VARCHAR(255)
    - `ordem`: INT DEFAULT 0
    - `created_at`: TIMESTAMP DEFAULT CURRENT_TIMESTAMP

## 3. Considerações de Implementação

- **Normalização**: O esquema segue a 3ª Forma Normal (3NF) para evitar redundâncias, com tabelas genéricas como `contatos` e `imagens` para maior eficiência.
- **Integridade**: Chaves estrangeiras (FK) com `ON DELETE CASCADE` ou `RESTRICT` garantem consistência. Índices em campos de busca (ex.: `status`, `numero_pedido`) otimizam performance.
- **Escalabilidade**: Tabelas como `pedidos` e `entregas` suportam partições por data (ex.: por mês) para grandes volumes. JSON em `itens_pedido.customizacoes` permite flexibilidade.
- **Alinhamento com a Aplicação**: Suporta todas as telas descritas (Home, Carrinho, Checkout, Status de Entrega, Notificações) com campos como `latitude`/`longitude` para mapas e `status` para rastreamento em tempo real.
- **Ferramentas**: Recomenda-se usar ferramentas como **Draw.io** (mencionada na documentação) para diagramas ER, integrando com o fluxo de desenvolvimento.

## 4. Ferramentas

- **MySQL Workbench**: Para modelagem, criação de scripts SQL e migrations.
- **Draw.io**: Para diagramas ER, integrado com Google Drive para colaboração.
- **PHP com PDO**: Para conexão segura com o banco no back-end (recomenda-se Laravel para migrations).

**Última atualização**: 09/09/2025  
**Responsável**: Hugo Otávio