# Arquitetura em Camadas — API REST de Tarefas

API REST de gerenciamento de tarefas construída para estudar **arquitetura em camadas** com Java e Spring, separando responsabilidades entre modelo, repositório, serviço e controlador.

## O que o projeto demonstra

- Entidade `Task` mapeada com **JPA** (`jakarta.persistence`)
- Validação de dados com **Bean Validation** (`@NotBlank`, `@Valid`)
- Redução de código repetitivo com **Lombok** (`@Data`, `@Builder`, construtores)
- Filtros e consultas organizadas por camada
- Descrição original do repositório: API REST completa com JPA, validação, filtros e arquitetura em camadas

## Tecnologias

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

## Estrutura em camadas

```text
Controller  -> recebe as requisições HTTP e valida a entrada
Service     -> regras de negócio
Repository  -> acesso ao banco de dados via JPA
Model       -> entidades do domínio, como Task
```

> Observação: este repositório guarda o estudo e a documentação do projeto. O código-fonte completo da API está sendo organizado para publicação.

## Autor

**Alexsander Rodrigues** — [github.com/fubukinar](https://github.com/fubukinar)
