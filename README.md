# Spring Boot Basic Project

Um projeto Spring Boot básico com as seguintes características:

-   **Spring Boot**: 3.5.4
-   **Java**: 24 (com compliance Java 17)
-   **Build Tool**: Maven
-   **Configuração**: YAML (application.yml)

## Estrutura do Projeto

```
src/
├── main/
│   ├── java/
│   │   └── com/example/springbootbasic/
│   │       ├── SpringBootBasicApplication.java
│   │       └── controller/
│   │           └── HelloController.java
│   └── resources/
│       └── application.yml
└── test/
    └── java/
        └── com/example/springbootbasic/
            ├── SpringBootBasicApplicationTests.java
            └── controller/
                └── HelloControllerTest.java
```

## Como Executar

### Requisitos

-   Java 17 ou superior
-   Maven 3.6+

### Comandos

1. **Compilar o projeto:**

    ```bash
    mvn clean compile
    ```

2. **Executar os testes:**

    ```bash
    mvn test
    ```

3. **Executar a aplicação:**

    ```bash
    mvn spring-boot:run
    ```

4. **Gerar o JAR:**

    ```bash
    mvn clean package
    ```

5. **Executar o JAR:**
    ```bash
    java -jar target/spring-boot-basic-0.0.1-SNAPSHOT.jar
    ```

## Endpoints Disponíveis

-   **GET /api/hello** - Retorna uma mensagem de saudação
-   **GET /api/health** - Verifica o status da aplicação
-   **GET /actuator/health** - Endpoint do Spring Actuator para health check

## Configuração

O arquivo `application.yml` contém:

-   Configurações de servidor (porta 8080)
-   Configurações de logging
-   Profiles de desenvolvimento e produção
-   Configurações do Spring Actuator

## Profiles

-   **development** - Profile padrão para desenvolvimento
-   **production** - Profile para produção com logs mais restritivos

Para executar com um profile específico:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=production
```

## Tecnologias Utilizadas

-   Spring Boot Web
-   Spring Boot Actuator
-   Spring Boot Test
-   JUnit 5
-   Maven
