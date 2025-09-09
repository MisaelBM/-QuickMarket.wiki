# 1. Introdução
Essa documentação define a estrutura do banco de dados, como entidades e relacionamentos.

# . SGBDR

Usaremos o SGBDR **MySQL** para criar o banco de dados da nossa aplicação, devido a facilidade de gerenciamento do sistema.

# . Tabelas

- **usuarios**: Tabela para armazenar os dados de usuários.
- **contatos_usuario**: Tabela para armazenar os contatos do usuário, como emails e telefones.
- **carrinho_usuario**: Armazena dados sobre o carrinho do usuário.
- **endereco_usuario**: Armazena dados sobre o endereço do usuário, como seu estado, cidade, etc.
- **cupons_usuario**: Armazena os cupons que o usuário tem disponível.
- **restaurantes**: Armazena dados referente ao restaurante.
- **contatos_restaurante**: Tabela para armazenar os contatos do restaurante, como emails e telefones.
- **promocoes_restaurante**: Guarda dados sobre as promoções ativa naquela restaurante, como desconto.
- **endereco_restaurante**: Armazena dados sobre o endereço do restaurante, como cidade, rua, etc.
- **formas_pagamento_restaurante**: Usado para armazenar as formas de pagamento que o restaurante aceita.
- **menus**: Guarda dados sobre os menus apenas, como seu nome e o restaurante pertencente.
- **categorias_menu**: Tabela que armazena a categoria de cada menu (Ex: "Frios", "Salgados").
- **pratos**: Armazena dados sobre os pratos de cada menu.
- **representante_legal**: Armazena dados do representante legal do estabelecimento.
- **contatos_representante**: Tabela para armazenar os contatos do usuário, como emails e telefones.
- **endereco_representante**: Armazena dados sobre o endereço do representante do restaurante, como seu estado, cidade, etc.