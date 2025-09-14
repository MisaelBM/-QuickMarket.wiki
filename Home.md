# 1. Introdução

O QuickMarket é uma plataforma de delivery de comida inspirada no iFood, projetada para conectar clientes a restaurantes locais, permitindo pedidos online, rastreamento de entregas e integração com métodos de pagamento digitais. O objetivo é oferecer uma experiência fluida para usuários finais (clientes), estabelecimentos comerciais (restaurantes) e administradores, com foco em escalabilidade, segurança e usabilidade. Este projeto é desenvolvido por uma equipe de desenvolvedores, com documentação centralizada no [GitHub Wiki](https://github.com/MisaelBM/-QuickMarket/wiki).

Esta documentação técnica detalha todos os aspectos do sistema, desde a arquitetura até o design da interface, com ênfase em clareza e completude. Baseada nos documentos existentes no Wiki, ela foi revisada para corrigir inconsistências, remover redundâncias e adicionar informações detalhadas, incluindo fluxos de usuário, exemplos práticos e decisões técnicas justificadas. O documento é destinado a desenvolvedores, gerentes de projeto e stakeholders técnicos interessados em entender ou contribuir com o QuickMarket.

**Objetivos do Projeto**:
- Criar uma plataforma escalável que suporte milhares de usuários simultâneos.
- Garantir uma interface intuitiva e acessível, com suporte a dispositivos móveis e desktop.
- Implementar um back-end robusto para gerenciar pedidos, pagamentos e entregas em tempo real.
- Assegurar conformidade com padrões de segurança, como LGPD, para proteção de dados pessoais.

**Escopo**:
- Cadastro e autenticação de usuários (clientes, restaurantes, administradores).
- Gerenciamento de cardápios, pedidos e entregas.
- Integração com APIs externas para pagamentos, geolocalização e notificações.
- Interface administrativa para relatórios e moderação.

**Última Atualização**: 13/09/2025  
**Responsável**: Equipe de Desenvolvimento (com contribuições de Hugo Otávio)

# 2. Estrutura e Tecnologias

O QuickMarket utiliza uma stack tecnológica moderna, escolhida para equilibrar desempenho, facilidade de manutenção e escalabilidade. Abaixo, detalhamos cada componente, incluindo justificativas para as escolhas e exemplos de uso.

## 2.1 Back-End

### 2.1.1 Prototipação
Antes do desenvolvimento, o back-end é prototipado usando fluxogramas para mapear fluxos lógicos, como o processo de criação de pedidos ou autenticação de usuários. Esses fluxogramas ajudam a identificar gargalos e inconsistências antes da codificação. Além disso, utilizamos Diagramas de Classes UML para modelar entidades (ex.: Usuário, Restaurante, Pedido) e suas interações, garantindo que a lógica de negócios seja clara. Por exemplo, o Diagrama de Classes define como um `Pedido` se relaciona com `Itens_Pedido` e `Restaurante`, facilitando a implementação de consultas SQL otimizadas.

**Ferramentas Utilizadas**:
- **Visual Paradigm**: Escolhido por sua interface colaborativa e recursos avançados de UML, embora o plano gratuito tenha limitações em exportação de diagramas.
- **Draw.io**: Alternativa open-source, integrada com Google Drive, usada para fluxogramas simples e acessíveis.

### 2.1.2 Código
O back-end é implementado em **PHP 8.3**, uma linguagem madura e amplamente utilizada em aplicações web, especialmente por sua compatibilidade com bancos relacionais e facilidade de integração com frameworks modernos. Escolhemos PHP por sua comunidade ativa, vasta documentação e suporte a servidores como Apache e Nginx, que são ideais para hospedagem em nuvem.

**Framework**: Inicialmente, optamos por uma abordagem personalizada com PHP puro para maior controle sobre a lógica de negócios. No entanto, frameworks como **Laravel** ou **Slim** podem ser adotados no futuro para roteamento, autenticação (via Laravel Passport) e validações automáticas. Um exemplo de rota para listar restaurantes seria:

```php
// Exemplo de rota em PHP puro
if ($_SERVER['REQUEST_METHOD'] === 'GET' && $_SERVER['REQUEST_URI'] === '/api/restaurantes') {
    $query = "SELECT * FROM restaurantes WHERE ativo = 1";
    $result = mysqli_query($conn, $query);
    $restaurantes = mysqli_fetch_all($result, MYSQLI_ASSOC);
    header('Content-Type: application/json');
    echo json_encode($restaurantes);
}
```

**Justificativa**: PHP foi escolhido em vez de Node.js ou Python (Flask/Django) devido à familiaridade da equipe, ampla disponibilidade de bibliotecas (ex.: Composer para gerenciar dependências) e integração nativa com MySQL.

### 2.1.3 Banco de Dados
O **MySQL 8.0** é o sistema gerenciador de banco de dados relacional (SGBDR) escolhido por sua robustez, escalabilidade e suporte a índices otimizados. Ele armazena dados críticos, como cadastros, pedidos e informações de entrega. A seção 4 detalha o schema completo.

## 2.2 Front-End

### 2.2.1 Design
O design da interface é prototipado no **Figma**, começando com wireframes de baixa fidelidade para definir a estrutura de navegação (ex.: home, carrinho, checkout). Após validação, evoluímos para mockups de alta fidelidade com interações detalhadas, como botões clicáveis e transições. Cada tela é projetada com foco na experiência do usuário (UX), garantindo navegação intuitiva e feedback visual claro.

**Exemplo de Fluxo no Figma**:
- **Tela de Login**: Usuário insere email/senha → Botão “Entrar” → Validação → Redirecionamento para Home.
- **Tela de Restaurante**: Lista de pratos com filtros → Clique em prato → Modal com detalhes e botão “Adicionar ao Carrinho”.

### 2.2.2 Código
O front-end utiliza **React.js** com **Next.js 14** para renderização server-side (SSR) e otimização de SEO. O framework **Shadcn** é adotado para componentes reutilizáveis (ex.: botões, modais, inputs), garantindo consistência visual e agilidade no desenvolvimento. **Tailwind CSS** é usado para estilização, permitindo ajustes rápidos sem CSS tradicional. Um exemplo de componente React seria:

```jsx
// Componente de Card de Restaurante
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

function RestauranteCard({ nome, descricao, imagem }) {
  return (
    <Card className="hover:shadow-lg transition-shadow">
      <CardHeader>
        <CardTitle>{nome}</CardTitle>
      </CardHeader>
      <CardContent>
        <img src={imagem} alt={nome} className="w-full h-40 object-cover" />
        <p>{descricao}</p>
        <button className="bg-green-500 text-white px-4 py-2 rounded">
          Ver Menu
        </button>
      </CardContent>
    </Card>
  );
}
```

**Justificativa**: Next.js foi escolhido por sua capacidade de combinar SSR e CSR, melhorando performance e SEO. Shadcn e Tailwind reduzem o tempo de desenvolvimento de interfaces.

### 2.2.3 Prototipação
Além de fluxogramas, utilizamos **Diagramas de Casos de Uso UML** para mapear interações do usuário. Por exemplo:
- **Ator: Cliente** → Caso de Uso: Fazer Pedido → Passos: Login → Busca Restaurante → Seleciona Pratos → Confirma Carrinho → Escolhe Pagamento → Finaliza.
Diagramas de Classes são evitados no front-end devido à natureza componentizada do React, mas fluxogramas detalham a navegação (ex.: Home → Restaurante → Carrinho).

## 2.3 Ferramentas Adicionais
- **Versionamento**: GitHub para repositório, issues e wiki colaborativa.
- **Testes**:
  - **Back-End**: PHPUnit para testes unitários e de integração.
  - **Front-End**: Jest e React Testing Library para testar componentes.
- **Integrações**:
  - **Pagamentos**: PagSeguro ou Mercado Pago (API REST para processar cartões, PIX e boletos).
  - **Geolocalização**: Google Maps API para calcular distâncias e sugerir restaurantes próximos.
  - **Notificações**: Firebase Cloud Messaging para atualizações de pedidos em tempo real.
- **Monitoramento**: New Relic ou Sentry para rastrear erros e performance.

***

**Última atualização**: 13/09/2025  
**Responsável**: Hugo Otávio
