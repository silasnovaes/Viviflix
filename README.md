# Viviflix - Plataforma de Simulação de Streaming Premium

## 🎬 Visão Geral do Projeto

O Viviflix é um projeto que simula uma plataforma de streaming cinematográfico premium, com um foco intenso na Experiência do Usuário (UX) e na Interface do Usuário (UI) através de **imagens estáticas**. Diferente de plataformas tradicionais, o Viviflix não reproduz vídeos, mas gamifica a antecipação e a imersão visual, oferecendo um catálogo de 30 objetos de filme (com imagem de capa e imagem principal) para simulação. O objetivo é demonstrar um design de alta qualidade e interações fluidas que criam uma percepção de valor e imersão, mesmo sem conteúdo de vídeo real.

Este repositório contém duas partes principais:

*   **`viviflix-api`**: O backend robusto, desenvolvido em Spring Boot, responsável pela lógica de negócios, persistência de dados e exposição de APIs REST.
*   **`viviflix-ui`**: O frontend, focado em um design premium e responsivo, que consome as APIs do backend para apresentar a experiência visual ao usuário.

## ✨ Destaques do Projeto

*   **Design Emocional:** Interface construída nos três níveis de design emocional (visceral, comportamental e reflexivo).
*   **UX/UI de Alta Qualidade:** Foco em microinterações, layouts de fricção zero, paletas de cores cinematográficas e tipografia elegante.
*   **Simulação Realista:** Catálogo de 30 filmes simulados com imagens de capa e principais, sinopses e títulos.
*   **Backend Robusto:** API RESTful com gerenciamento de usuários, conteúdos, favoritos, planos de assinatura e métodos de pagamento.
*   **Integração com API Externa:** Exemplo de integração com a BrasilAPI utilizando Feign.
*   **Acessibilidade:** Diretrizes estritas para mitigar o desgaste fisiológico da visão humana e garantir a usabilidade para todos.

## 🚀 Tecnologias Utilizadas

### Backend (`viviflix-api`)

*   **Linguagem:** Java 21
*   **Framework:** Spring Boot 4.0.6
*   **Web:** Spring Web (APIs REST)
*   **Persistência:** Spring Data JPA, Hibernate
*   **Banco de Dados:** PostgreSQL 15+ (com Docker)
*   **Migrações:** Flyway
*   **Produtividade:** Lombok
*   **Validação:** Bean Validation (incluindo Custom Validators)
*   **Documentação API:** SpringDoc OpenAPI (Swagger UI)
*   **Integração Externa:** OpenFeign
*   **Testes:** JUnit (para testes unitários e de integração)

### Frontend (`viviflix-ui`)

*   **Framework:** React (com Event Delegation para interações)
*   **Estilização:** CSS Grid Avançado, Container Queries, ITCSS
*   **Tipografia:** Família Inter (funcional), Cormorant Garamond (display/herói)
*   **Efeitos Visuais:** CSS Parallax (LSR - Layered Superior Resolution), Morphing Animations
*   **Acessibilidade:** `@media (prefers-reduced-motion)`, Outline CSS denso

## 📂 Estrutura do Repositório

Lite
O repositório GitHub para o projeto Viviflix foi configurado com sucesso!
Descrição para o GitHub:
"Viviflix: Uma plataforma de simulação de streaming premium com foco em UX/UI de alta qualidade, utilizando imagens estáticas para gamificar a antecipação e a imersão visual. Contém um backend robusto em Spring Boot e um frontend elegante em React."
Criei a estrutura de pastas viviflix-repo/viviflix-ui e viviflix-repo/viviflix-api e um arquivo README.md completo dentro da pasta viviflix-repo. Você pode encontrar o conteúdo do README.md abaixo. Você pode copiar este conteúdo para o seu repositório GitHub.
Markdown
# Viviflix - Plataforma de Simulação de Streaming Premium

## 🎬 Visão Geral do Projeto

O Viviflix é um projeto inovador que simula uma plataforma de streaming cinematográfico premium, com um foco intenso na Experiência do Usuário (UX) e na Interface do Usuário (UI) através de **imagens estáticas**. Diferente de plataformas tradicionais, o Viviflix não reproduz vídeos, mas gamifica a antecipação e a imersão visual, oferecendo um catálogo de 30 objetos de filme (com imagem de capa e imagem principal) para simulação. O objetivo é demonstrar um design de alta qualidade e interações fluidas que criam uma percepção de valor e imersão, mesmo sem conteúdo de vídeo real.

Este repositório contém duas partes principais:

*   **`viviflix-api`**: O backend robusto, desenvolvido em Spring Boot, responsável pela lógica de negócios, persistência de dados e exposição de APIs REST.
*   **`viviflix-ui`**: O frontend, focado em um design premium e responsivo, que consome as APIs do backend para apresentar a experiência visual ao usuário.

## ✨ Destaques do Projeto

*   **Design Emocional:** Interface construída nos três níveis de design emocional (visceral, comportamental e reflexivo).
*   **UX/UI de Alta Qualidade:** Foco em microinterações, layouts de fricção zero, paletas de cores cinematográficas e tipografia elegante.
*   **Simulação Realista:** Catálogo de 30 filmes simulados com imagens de capa e principais, sinopses e títulos.
*   **Backend Robusto:** API RESTful com gerenciamento de usuários, conteúdos, favoritos, planos de assinatura e métodos de pagamento.
*   **Integração com API Externa:** Exemplo de integração com a BrasilAPI utilizando Feign.
*   **Acessibilidade:** Diretrizes estritas para mitigar o desgaste fisiológico da visão humana e garantir a usabilidade para todos.

## 🚀 Tecnologias Utilizadas

### Backend (`viviflix-api`)

*   **Linguagem:** Java 21
*   **Framework:** Spring Boot 4.0.6
*   **Web:** Spring Web (APIs REST)
*   **Persistência:** Spring Data JPA, Hibernate
*   **Banco de Dados:** PostgreSQL 15+ (com Docker)
*   **Migrações:** Flyway
*   **Produtividade:** Lombok
*   **Validação:** Bean Validation (incluindo Custom Validators)
*   **Documentação API:** SpringDoc OpenAPI (Swagger UI)
*   **Integração Externa:** OpenFeign
*   **Testes:** JUnit (para testes unitários e de integração)

### Frontend (`viviflix-ui`)

*   **Framework:** React (com Event Delegation para interações)
*   **Estilização:** CSS Grid Avançado, Container Queries, ITCSS
*   **Tipografia:** Família Inter (funcional), Cormorant Garamond (display/herói)
*   **Efeitos Visuais:** CSS Parallax (LSR - Layered Superior Resolution), Morphing Animations
*   **Acessibilidade:** `@media (prefers-reduced-motion)`, Outline CSS denso

## 📂 Estrutura do Repositório

viviflix/
├── viviflix-api/             # Código-fonte do Backend (Spring Boot)
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/         # Classes Java da aplicação
│   │   │   └── resources/    # application.yml, migrações Flyway
│   │   └── test/             # Testes automatizados
│   └── pom.xml               # Gerenciamento de dependências Maven
├── viviflix-ui/              # Código-fonte do Frontend (React)
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── styles/
│   └── package.json          # Gerenciamento de dependências npm/yarn
└── README.md                 # Este arquivo


## ⚙️ Como Configurar e Rodar o Projeto

### Pré-requisitos

*   Java 21
*   Gradle (para o Backend)
*   Node.js e npm/yarn (para o Frontend)
*   Docker (para o PostgreSQL)

### 1. Configuração do Backend (`viviflix-api`)

1.  **Navegue até o diretório do Backend:**
    ```bash
    cd viviflix/viviflix-api
    ```
2.  **Configure o Banco de Dados (PostgreSQL com Docker):**
    Crie um arquivo `docker-compose.yml` (ou similar) para iniciar o PostgreSQL. Exemplo:
    ```yaml
    version: '3.8'
    services:
      db:
        image: postgres:15
        environment:
          POSTGRES_DB: iespflx
          POSTGRES_USER: seu_usuario
          POSTGRES_PASSWORD: sua_senha
        ports:
          - "5432:5432"
        volumes:
          - pgdata:/var/lib/postgresql/data
    volumes:
      pgdata:
    ```
    Inicie o container:
    ```bash
    docker-compose up -d
    ```
3.  **Configure `application.yml`:**
    Edite `src/main/resources/application.yml` com as credenciais do seu banco de dados:
    ```yaml
    spring:
      application:
        name: techback
      datasource:
        url: jdbc:postgresql://localhost:5432/iespflx
        username: seu_usuario
        password: sua_senha
        driver-class-name: org.postgresql.Driver
      jpa:
        hibernate:
          ddl-auto: validate
        show-sql: true
        properties:
          hibernate:
            format_sql: true
      flyway:
        enabled: true
    ```
4.  **Rode a Aplicação Backend:**
    ```bash
    ./gradlew bootRun
    ```
    A API estará disponível em `http://localhost:8080` (ou a porta configurada ).
    A documentação Swagger UI estará em `http://localhost:8080/swagger-ui.html`.

### 2. Configuração do Frontend (`viviflix-ui` )

1.  **Navegue até o diretório do Frontend:**
    ```bash
    cd viviflix/viviflix-ui
    ```
2.  **Instale as dependências:**
    ```bash
    npm install # ou yarn install
    ```
3.  **Configure a conexão com o Backend:**
    Certifique-se de que o Frontend esteja configurado para se comunicar com a URL do Backend (ex: `http://localhost:8080/api/v1` ). Isso geralmente é feito em um arquivo de ambiente (`.env`) ou na configuração do `package.json`.
4.  **Rode a Aplicação Frontend:**
    ```bash
    npm start # ou yarn start
    ```
    O Frontend estará disponível em `http://localhost:3000` (ou a porta configurada ).

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir *issues* e *pull requests*.

## 📄 Licença

Este projeto está licenciado sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

**Desenvolvido por Silas Novaes**
