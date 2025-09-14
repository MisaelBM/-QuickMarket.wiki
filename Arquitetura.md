# 3. Arquitetura

O QuickMarket adota uma arquitetura **client-server** com uma **API RESTful** como ponto central de comunicação. No back-end, utilizamos o padrão **MVC** para estruturar a lógica de negócios, dados e respostas, enquanto o front-end mantém **React/Next.js** com uma abordagem componentizada. Inicialmente, usamos uma abordagem monolítica para simplificar o desenvolvimento, mas a estrutura foi projetada para permitir uma transição futura para microservices, separando módulos como autenticação, pedidos e entregas.

## 3.1 Visão Geral
- **Cliente (Front-End)**: Interface web/mobile construída em React/Next.js, consumindo a API via requisições HTTP (usando Axios ou Fetch).
- **Servidor (Back-End)**: PHP estruturado em MVC, onde:
  - **Model**: Gerencia dados e interage com o MySQL (ex.: Eloquent ORM no Laravel).
  - **View**: Respostas JSON para a API RESTful, sem renderização de templates HTML (já que o front-end é separado).
  - **Controller**: Processa requisições, valida entradas e coordena a interação entre Model e View.
- **Banco de Dados**: MySQL armazena dados estruturados de forma relacional.
- **Camadas Adicionais**:
  - **Autenticação**: JWT para sessões seguras, com tokens renováveis e validação em cada requisição.
  - **Cache**: Redis para armazenar consultas frequentes, como listas de restaurantes populares, reduzindo carga no banco.
  - **Fila de Tarefas**: RabbitMQ para processar tarefas assíncronas, como envio de notificações ou atualização de status de entrega.
- **Deploy**: Hospedagem em nuvem (AWS EC2 ou Heroku), com CI/CD via GitHub Actions para automação de builds e deploy.

## 3.2 Fluxo de Dados
1. O usuário acessa a interface (web/mobile) e faz login (POST /api/login com email/senha).
2. O **Controller** de autenticação valida credenciais, consulta o **Model** de usuário no banco, gera um JWT e retorna ao cliente via **View** (JSON).
3. O cliente envia requisições autenticadas (ex.: GET /api/restaurantes?lat=-23.55&lng=-46.63) com o token no header.
4. O **Controller** correspondente processa a requisição, consulta o **Model** (banco ou cache) e retorna dados em JSON via **View**.
5. O front-end renderiza os dados dinamicamente, usando componentes React.

**Exemplo de Requisição**:
```
GET /api/restaurantes?lat=-23.55&lng=-46.63 HTTP/1.1
Host: api.quickmarket.com
Authorization: Bearer <JWT_TOKEN>
Accept: application/json
```

**Resposta**:
```json
[
  {
    "id": 1,
    "nome": "Pizza Express",
    "descricao": "Pizzas artesanais",
    "distancia_km": 2.5
  },
  {
    "id": 2,
    "nome": "Burger Mania",
    "descricao": "Hambúrgueres gourmet",
    "distancia_km": 1.8
  }
]
```

## 3.3 Segurança
- **HTTPS**: Todas as comunicações usam SSL/TLS.
- **SQL Injection**: Uso de Prepared Statements no PHP (ou Eloquent ORM no Laravel) para consultas seguras.
- **Rate Limiting**: Implementado via middleware (ex.: Laravel Throttle) para evitar abusos.
- **LGPD**: Dados pessoais (ex.: CPF, email) são armazenados criptografados, com consentimento explícito do usuário.
- **Autenticação**: Tokens JWT com expiração curta (ex.: 1 hora) e refresh tokens, gerenciados por um **Controller** dedicado.

## 3.4 Escalabilidade
- **Banco de Dados**: Replicação master-slave para consultas de leitura, com sharding futuro para grandes volumes.
- **Back-End**: Load balancing com múltiplas instâncias PHP-FPM, organizadas em MVC.
- **Assets Estáticos**: CDN (ex.: Cloudflare) para entrega rápida de imagens e scripts.
- **Cache**: Redis para armazenar sessões e resultados de consultas frequentes, integrado aos **Models**.

## 3.5 Decisões Arquiteturais
- **MVC no Back-End**: Escolhemos MVC para organizar o código em camadas claras, facilitando manutenção e testes. O **Model** encapsula a lógica de dados, o **Controller** gerencia requisições e a **View** entrega respostas JSON para o front-end.
- **Monolito vs. Microservices**: Optamos por um monolito inicial para acelerar o desenvolvimento e reduzir complexidade. Microservices serão considerados quando o volume de requisições justificar (ex.: >10.000 usuários simultâneos).
- **REST vs. GraphQL**: REST foi escolhido por sua simplicidade e ampla adoção, com endpoints gerenciados por **Controllers**. GraphQL pode ser avaliado para reduzir over-fetching em cenários complexos.

***

**Última atualização**: 13/09/2025  
**Responsável**: Hugo Otávio