<div align="center">

# 🍷 Vinheria Agnello

**Do e-commerce à adega inteligente: vendas online, análise de dados, IoT e microsserviços para uma vinheria familiar.**

Projeto desenvolvido ao longo de sete fases pela equipe **WineTech**.

![Java](https://img.shields.io/badge/Java-Servlets%20%2B%20JSP-ED8B00?logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8%20Minimal%20API-512BD4?logo=dotnet&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)

---

## 📌 Sobre o projeto

A **Vinheria Agnello** é uma loja física conhecida pelo atendimento personalizado do senhor Giulio e de sua filha Bianca, mas sem presença digital nem vendas online. O projeto propõe levar essa experiência para o ambiente digital e, nas fases seguintes, modernizar também a operação:

- 🛒 **E-commerce** com descrição detalhada de cada rótulo, notas de sabor, avaliações e carrinho.
- 📊 **Análise de dados** das vendas, com dashboard em Power BI e classificação de sucesso de venda com KNN.
- 📱 **App Android** com catálogo de produtos e cache local, consumindo uma API em C#.
- 📡 **IoT na adega**, monitorando temperatura, umidade e luminosidade.
- 🧩 **Arquitetura de microsserviços** com eventos, API Gateway e rastreabilidade por QR Code.
- 🔐 **Infraestrutura e segurança:** Docker, pipeline no Jenkins, JWT e auditoria de tráfego com Wireshark.

### Público-alvo

| Perfil | O que busca |
|---|---|
| **Especialista** | Origem, safra, uva, processo de produção, avaliações e recomendações técnicas |
| **Entusiasta** | Novos rótulos e regiões, harmonizações e descrições de sabor |
| **Iniciante** | Opções suaves e acessíveis, com orientação simples para escolher |

---

## 🗺️ Fases do projeto

| Fase | Entrega | Tecnologias |
|---|---|---|
| **1** | Escopo do produto, público-alvo e protótipos (cadastro, login, usuário, home e página do vinho) | Figma |
| **2** | Site de e-commerce com login, catálogo, página do vinho e carrinho | Java (Servlets/JSP), PostgreSQL, Maven |
| **3** | Análise de dados, dashboard e modelo de classificação | Power BI, KNN |
| **4** | API de estoque e app Android com cache local | C# (.NET), SQLite, Kotlin, Compose, Room, Retrofit |
| **5** | Solução de IoT para monitoramento da adega | ESP32, DHT22, LDR |
| **6** | Documento de arquitetura de microsserviços e APIs | Kong, Kafka, PostgreSQL, TimescaleDB |
| **7** | Infraestrutura, pipeline CI/CD e comunicação segura | Docker, Jenkins, JWT, TLS, Wireshark |

---

## 🎨 Fase 1: Escopo e protótipos

O documento define o problema, o público-alvo e a solução, e traz protótipos de cinco telas: **Cadastro**, **Login**, **Usuário**, **Home** e **Página do Vinho**.

🔗 [Protótipo no Figma](https://www.figma.com/proto/Ix2IBBtcsWX6AZsTKbmOFk/VINHERIA-AGNELLO?node-id=0-1&t=Ohygc2H9TcU4gS6k-1)

---

## 🛒 Fase 2: Site de e-commerce

Aplicação web em **Java** com **Servlets** e **JSP** (JSTL), empacotada como `war` e ligada a um banco **PostgreSQL** por JDBC, no padrão MVC com DAOs.

### Rotas

| Rota | Origem | O que faz |
|---|---|---|
| `/home` | `HomeServlet` | Vitrine com os vinhos disponíveis |
| `/vinho` | `VinhoServlet` | Página de detalhe do vinho, com características e comentários |
| `/cadastro` | `CadastroServlet` | Cria a conta do cliente |
| `/login` e `/logout` | `LoginServlet`, `LogoutServlet` | Entrar e sair (sessão) |
| `/carrinho/adicionar` | `CarrinhoServlet` | Adiciona um vinho ao carrinho |
| `/usuario/senha` | `AlterarSenhaServlet` | Troca de senha (página protegida por `AuthSessionFilter`) |

### Destaques

- Filtro de autenticação por sessão para a página de alteração de senha e filtro de codificação (UTF-8).
- Carrinho lateral (*drawer*) incluído nas páginas.
- Imagens dos vinhos podem vir do **Azure Blob Storage**, configurando a variável `AZURE_STORAGE_BLOB_BASE_URL`.
- Conexão configurável por variáveis de ambiente: `DATABASE_URL`, `DATABASE_USER` e `DATABASE_PASSWORD`.

### Modelo relacional

```mermaid
erDiagram
    USUARIO ||--o{ ENDERECO : possui
    USUARIO ||--o{ COMENTARIO : escreve
    VINHO ||--o{ COMENTARIO : recebe
    USUARIO ||--o{ CARRINHO : tem
    CARRINHO ||--o{ CARRINHO_ITEM : contem
    VINHO ||--o{ CARRINHO_ITEM : "está em"

    USUARIO {
        serial id_usuario PK
        varchar nome
        varchar email UK
        varchar senha
    }
    ENDERECO {
        serial id_endereco PK
        int id_usuario FK
        varchar rua
        varchar numero
        varchar cidade
        varchar estado
        varchar cep
    }
    VINHO {
        serial id_vinho PK
        varchar nome
        varchar tipo
        varchar regiao
        varchar uva
        decimal teor_alcoolico
        int intensidade
        int encorpado
        int acucar
        int acidez
        decimal valor
        int quantidade_estoque
        decimal avaliacao_critica
    }
    COMENTARIO {
        serial id_comentario PK
        int id_usuario FK
        int id_vinho FK
        text texto
        int nota
        timestamp data_comentario
    }
    CARRINHO {
        serial id_carrinho PK
        int id_usuario FK
    }
    CARRINHO_ITEM {
        serial id_item PK
        int id_carrinho FK
        int id_vinho FK
        int quantidade
    }
```

### Como executar

Pré-requisitos: JDK 11 ou superior, Maven, um servidor de servlets (Tomcat 9) e um PostgreSQL com o script `database/postgre-sql-schema.sql` executado.

1. Defina as variáveis `DATABASE_URL`, `DATABASE_USER` e `DATABASE_PASSWORD` no ambiente do servidor.
2. Gere o pacote com `mvn clean package`.
3. Faça o deploy do `war` gerado no Tomcat e abra `/home`.

> ⚠️ **Nunca versione credenciais de banco.** Mantenha usuário e senha apenas em variáveis de ambiente.

---

## 📊 Fase 3: Análise de dados e KNN

A partir de `dados.csv` (29 vendas) foi montado um dashboard no **Power BI** (`agnello-dashboard.pbix`) e treinado um classificador **KNN** para prever se uma venda será bem-sucedida.

### Atributos de entrada

| Atributo | O que representa |
|---|---|
| `Tipo_Vinho` | Tinto, branco, rosé ou espumante |
| `Faixa_Preco` | Econômico, intermediário ou premium |
| `Canal_Venda` | E-commerce, loja física, aplicativo ou televendas |
| `Regiao_Cliente` | Região de destino do cliente |
| `Perfil_Cliente` | Novo, recorrente ou clube de assinatura |
| `Quantidade_Garrafas` | Volume da venda |
| `Tempo_Entrega` | Prazo de entrega |
| `Desconto_Aplicado` | Desconto concedido |
| `Avaliacao_Cliente` | Nota dada pelo cliente |
| `Campanha_Marketing` | Origem da venda (Instagram, Google Ads, e-mail, orgânico) |

O alvo é `Status_Sucesso_Venda` (0 ou 1). Os dados foram divididos em **80% treino e 20% teste**, com **K = 5**.

### Resultados

| Métrica | Valor |
|---|---|
| Acurácia | ≈ 0,83 |
| Precisão | 0,84 |
| Recall | 0,88 |
| F1-Score | 0,86 |

### Principais insights

- Algumas regiões concentram maior volume e maior taxa de sucesso.
- Canais digitais (e-commerce e aplicativo) tiveram melhor desempenho que os tradicionais.
- Avaliações mais altas do cliente tendem a acompanhar vendas bem-sucedidas.
- Tempo de entrega, perfil do cliente e tipo de vinho influenciam o resultado.

> Os dados foram ajustados para evitar correlação excessiva, que geraria acurácia irreal (*overfitting*). O dashboard `.pbix` abre no Power BI Desktop.

---

## 📱 Fase 4: API de estoque e app Android

### Backend (C#, .NET 8)

API mínima com persistência em **SQLite** e organização em repositório e serviço. Ao subir, cria o banco e insere dois produtos de exemplo.

| Projeto | Função |
|---|---|
| `Agnello.Api` | API REST (`http://localhost:5000`) |
| `Agnello.Persistence` | Domínio (`Produto`), repositório SQLite e `EstoqueService` com validações |
| `Agnello.Persistence.Tests` | Testes de persistência |

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/api/produtos` | Lista os produtos |
| `GET` | `/api/produtos/{id}` | Busca um produto |
| `POST` | `/api/produtos` | Cadastra um produto |
| `PUT` | `/api/produtos/{id}` | Atualiza um produto |
| `DELETE` | `/api/produtos/{id}` | Exclui um produto |

Exemplo de `POST /api/produtos`:

```json
{
  "nome": "Cabernet Reserva",
  "tipo": "Tinto",
  "regiao": "Serra Gaucha",
  "uva": "Cabernet Sauvignon",
  "teorAlcoolico": 13.5,
  "intensidade": 4,
  "encorpado": 4,
  "acucar": 1,
  "acidez": 3,
  "valor": 89.90,
  "quantidadeEstoque": 12,
  "avaliacaoCritica": 4.7
}
```

```bash
cd "Agnello backend"
dotnet run --project Agnello.Api/Agnello.Api.csproj
```

### App Android (Kotlin)

App em **Jetpack Compose** com arquitetura em camadas: a API é consumida com **Retrofit** e os dados ficam em cache local com **Room**, então o catálogo continua disponível sem conexão.

```mermaid
flowchart LR
    UI["Compose<br/>ProdutoScreen"] --> VM["ProdutoViewModel"]
    VM --> RP["ProdutoRepository"]
    RP -- "Retrofit" --> API["API C#<br/>:5000"]
    RP -- "Room" --> DB[("Cache local")]
```

1. Abra a pasta `Agnello frontend` no Android Studio e execute o módulo `app`.
2. No emulador a API é acessada por `http://10.0.2.2:5000/`. Em celular físico, troque o `BASE_URL` em `data/AppContainer.kt` pelo IP da sua máquina na rede local.

---

## 📡 Fase 5: IoT na adega

Monitoramento contínuo das adegas de carvalho com **ESP32**, sensor **DHT22** (temperatura e umidade) e **LDR** (luminosidade). As faixas de conservação adotadas são:

| Variável | Faixa ideal | Por que importa |
|---|---|---|
| Temperatura | 12 °C a 16 °C | Calor acelera reações indesejadas; frio excessivo precipita tártaro |
| Umidade | 60% a 70% | Abaixo, a rolha resseca e deixa o oxigênio entrar; acima, surgem fungos |
| Luminosidade | até 100 lux | A luz degrada os taninos (*goût de lumière*) |

---

## 🧩 Fase 6: Arquitetura de microsserviços

O domínio foi dividido por DDD em cinco microsserviços, com **Kong API Gateway** na borda, autenticação **JWT (Keycloak)** e **Apache Kafka** como barramento de eventos.

```mermaid
flowchart TB
    CL["App Mobile Enólogo • Dashboard Web • Portal Público QR Code"] --> GW["Kong API Gateway<br/>JWT • Rate Limiting • SSL"]
    GW --> P["Production"]
    GW --> T["Traceability"]
    GW --> O["Order / Inventory"]
    GW --> Q["Quality & Telemetry"]
    P & T & O & Q --> K{{"Apache Kafka"}}
    K --> N["Notification"]
    S["Sensores da adega<br/>MQTT → Kafka"] --> K
```

| Microsserviço | Responsabilidade | Banco |
|---|---|---|
| `production-service` | Colheitas, tanques, fermentação, maturação e envase | PostgreSQL |
| `traceability-service` | Genealogia do lote, QR Code e portal público de procedência | PostgreSQL |
| `order-inventory-service` | Pedidos, reserva de garrafas e estoque de insumos | PostgreSQL |
| `quality-service` | Telemetria da adega, laudos laboratoriais e detecção de desvios | TimescaleDB + PostgreSQL |
| `notification-service` | Alertas e notificações por SMS, push e e-mail | PostgreSQL |

**Padrões aplicados:** API Gateway, Service Discovery, Database per Service, Saga por coreografia, Circuit Breaker (Resilience4j) e Transactional Outbox.

Exemplo de Saga: `producao.lote.finalizado` → o serviço de rastreabilidade gera o QR Code e publica `rastreabilidade.lote.gerado` → o serviço de pedidos incrementa o estoque e o lote fica disponível para venda.

---

## 🔐 Fase 7: Infraestrutura, CI/CD e segurança

Dois microsserviços foram colocados em prática: **quality-service** (ingere telemetria em `POST /api/v1/telemetry/ingest` e dispara alertas quando a temperatura ou a umidade saem da faixa) e **notification-service** (recebe os alertas em `POST /api/v1/alerts`).

### Rede com Docker (DHCP e DNS)

| Item | Valor |
|---|---|
| Rede | `vinheria-network` (bridge, `172.28.0.0/16`, gateway `172.28.0.1`) |
| `notification-service` | `172.28.0.10`, portas 5001 (HTTP) e 5441 (HTTPS) |
| `quality-service` | `172.28.0.20`, porta 5002 |
| DNS | Resolução interna pelo nome do serviço (`http://notification-service:5001`) |

### Pipeline no Jenkins

```mermaid
flowchart LR
    A["Checkout"] --> B["Build & Test"] --> C["DevSecOps<br/>Security Scan"] --> D["Deploy em<br/>deploy/production"]
```

### Segurança

- **JWT (HMAC-SHA256):** o endpoint de alertas exige `Authorization: Bearer`, com token de 15 minutos. Sem token válido, a API responde `401` ou `403`.
- **HTTPS (TLS 1.3):** o canal seguro foi comparado com HTTP puro em capturas no **Wireshark**. No HTTP, o token e o alerta aparecem em texto claro; no HTTPS, o conteúdo trafega cifrado.

---

## 📁 Estrutura da entrega

```text
Agnello/
├── Fase 1: documento com escopo e protótipos (PDF)
├── Fase 2: projeto/                 # site Java (Maven, war)
│   ├── database/postgre-sql-schema.sql
│   └── src/main/
│       ├── java/br/com/fiap/agnello/    # servlet, dao, model, filter, util, cloud
│       └── webapp/                      # JSP, CSS e WEB-INF
├── Fase 3: dados.csv, agnello_doc.pdf e agnello-dashboard.pbix
├── Fase 4: Entrega/
│   ├── Agnello backend/             # API C# + persistência SQLite + testes
│   └── Agnello frontend/            # app Android (Compose, Room, Retrofit)
├── Fase 5: solução de IoT (ESP32)
├── Fase 6: documento de arquitetura de microsserviços (PDF)
└── Fase 7: documento de infraestrutura, Jenkins e segurança (PDF)
```

---

## 🛠️ Tecnologias

| Área | Tecnologias |
|---|---|
| Site | Java 11, Servlets 4, JSP/JSTL, JDBC, PostgreSQL, Maven, Azure Blob Storage (imagens) |
| API de estoque | C# / .NET 8, ASP.NET Core Minimal API, SQLite |
| App Android | Kotlin 2.2, Jetpack Compose, Room, Retrofit |
| Dados | Power BI, KNN (K = 5) |
| IoT | ESP32, DHT22, LDR |
| Arquitetura | Kong, Keycloak, Kafka, PostgreSQL, TimescaleDB, Resilience4j |
| DevOps e segurança | Docker Compose, Jenkins, JWT, TLS 1.3, Wireshark |

---

## 🔮 Próximos passos

- Conectar o site da Fase 2 e o app da Fase 4 a uma mesma API, unificando o catálogo.
- Armazenar senhas dos clientes com hash e adicionar autenticação por token ao site e à API de estoque.
- Integrar a telemetria do ESP32 ao `quality-service` e aos alertas.
- Implementar os demais microsserviços (produção, rastreabilidade e pedidos) e o fluxo de eventos no Kafka.
- Treinar o modelo KNN com um volume maior de vendas reais.
