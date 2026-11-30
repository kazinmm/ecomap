# 🌱 EcoMap — Diagnóstico Técnico e Arquitetural do Back-End

**Projeto Integrador — Diagnóstico Técnico e Arquitetural**

**Equipe:**
- André Paulo Feitosa
- Kaio Castro Zambon

**Repositório:** https://github.com/kazinmm/ecomap

---

## 1. Visão Geral do Projeto

O **EcoMap** é uma aplicação web desenvolvida com o objetivo de facilitar a localização e visualização de pontos ecológicos, permitindo que usuários encontrem locais relacionados à sustentabilidade e à preservação ambiental.

A solução utiliza um mapa interativo para apresentar os pontos ecológicos cadastrados.

### Papel do Back-End

O Back-End é responsável por disponibilizar os dados dos pontos ecológicos por meio de uma API REST, permitindo que o Front-End consulte essas informações e as apresente de maneira visual no mapa.

---

## 2. Stack Tecnológica

O projeto utiliza as seguintes tecnologias:

| Tecnologia | Finalidade |
|---|---|
| Java | Linguagem de programação do Back-End |
| Spring Boot | Desenvolvimento da aplicação e API REST |
| Maven | Gerenciamento de dependências e construção do projeto |
| HTML5 | Estrutura do Front-End |
| CSS3 | Estilização da interface |
| JavaScript | Interatividade e comunicação com a API |
| Leaflet | Exibição do mapa interativo |

### Justificativa da escolha

A utilização do Java com Spring Boot permite desenvolver uma API organizada, modular e preparada para futuras expansões. O ecossistema Spring oferece recursos para criação de endpoints REST, gerenciamento de dependências e integração futura com bancos de dados.

---

## 3. O que já foi implementado

Nesta etapa, foram desenvolvidas as funcionalidades fundamentais para a comunicação entre o Back-End e o Front-End.

### API REST

Foi desenvolvido o endpoint:

`GET /api/pontos`

Sua responsabilidade é disponibilizar a lista de pontos ecológicos em formato JSON para consumo pelo Front-End.

### Arquitetura em camadas

O Back-End possui separação de responsabilidades por meio dos seguintes componentes:

- **Controller:** recebe e gerencia as requisições HTTP.
- **Model:** representa a estrutura dos pontos ecológicos.
- **Service:** concentra a lógica de disponibilização dos dados.

### Integração com o Front-End

O Front-End utiliza JavaScript e `fetch()` para realizar requisições à API, permitindo apresentar os pontos ecológicos no mapa e na interface.

---

## 4. Matriz de Mapeamento de Conceitos

A tabela abaixo apresenta o diagnóstico atual da aplicação, relacionando os conceitos estudados durante o semestre com sua implementação no Projeto Integrador.

### 4.1 Arquitetura e comunicação

| Conceito | Status | Evidência / Justificativa |
|---|---|---|
| 1. Padrão Arquitetural (REST) | [X] Já utilizou | Implementação de API REST com comunicação HTTP/JSON e endpoint GET `/api/pontos`, mantendo Front-End e Back-End separados. |
| 2. Semântica HTTP | [X] Já utilizou | Utilização do método GET para consulta dos pontos ecológicos, retornando status 200 em consultas bem-sucedidas. Métodos POST, PUT e DELETE ainda não foram implementados. |
| 3. Integração Front-End e CORS | [ ] Já utilizou / [X] Vai utilizar | O Front-End realiza requisições utilizando fetch(). A configuração efetiva de CORS no Back-End deverá ser verificada e, caso ainda não esteja implementada, será configurada para permitir a comunicação entre as origens. |
| 4. Clean Code e Arquitetura em Camadas | [X] Já utilizou | Separação de responsabilidades nos pacotes Controller, Model e Service. A camada Repository e DTOs serão avaliados na evolução da aplicação. |

### 4.2 Persistência e segurança

| Conceito | Status | Evidência / Justificativa |
|---|---|---|
| 5. Persistência de Dados (SQL / ORM / Migrations / Seed) | [X] Vai utilizar | Atualmente os pontos ecológicos são armazenados em memória no Service. Será implementado banco de dados relacional utilizando JPA/Hibernate, com Repository e carga inicial de dados. |
| 6. Segurança: Hash de Senhas e JWT (AuthN) | [X] Não se aplica | A aplicação atualmente funciona como catálogo público de consulta, sem cadastro ou autenticação de usuários. |
| 7. Controle de Acesso: RBAC e Proteção contra IDOR (AuthZ) | [X] Não se aplica | Não existem contas de usuários, perfis de acesso ou recursos privados que exijam controle de titularidade na versão atual. |

### 4.3 Documentação e infraestrutura

| Conceito | Status | Evidência / Justificativa |
|---|---|---|
| 8. Documentação Viva (OpenAPI / Swagger UI) | [X] Vai utilizar | Será adicionada documentação interativa com Swagger/OpenAPI para descrever e testar os endpoints da API. |
| 9. Conteinerização (Docker) | [X] Vai utilizar | A aplicação atualmente é executada localmente com Maven e Spring Boot na porta 8080. Será criado Dockerfile e Docker Compose para facilitar a execução integrada com o banco de dados. |
| 10. Produção, Governança e Observabilidade | [X] Vai utilizar | Atualmente são utilizados os logs padrão do Spring Boot/Tomcat. Estão planejados health checks, tratamento global de exceções e publicação da aplicação em ambiente de produção. |

---

## 5. Roadmap Técnico

Para a próxima etapa de desenvolvimento, foram definidas as seguintes prioridades:

1. **Persistência:** implementar banco de dados relacional com Spring Data JPA e Hibernate.
2. **Organização:** adicionar Repository e melhorar a separação de responsabilidades.
3. **Documentação:** integrar Swagger/OpenAPI.
4. **Infraestrutura:** criar Dockerfile e Docker Compose.
5. **Confiabilidade:** implementar tratamento global de exceções e monitoramento.
6. **Publicação:** preparar a aplicação para execução em ambiente de produção.

---

## 6. Desafio Técnico

Um dos desafios do desenvolvimento é estruturar a integração entre o Front-End e o Back-End, garantindo que os dados disponibilizados pela API sejam corretamente consumidos e apresentados no mapa.

Outro ponto importante é a evolução do armazenamento em memória para uma estrutura persistente, permitindo que os pontos ecológicos sejam mantidos mesmo após reinicializações da aplicação.

Esses desafios orientam as próximas etapas do desenvolvimento e a evolução arquitetural do projeto.

---

## 7. Considerações Finais

O diagnóstico demonstra que o EcoMap já possui uma estrutura inicial de Back-End baseada em API REST, com comunicação entre as camadas e organização básica do código.

Entretanto, ainda existem melhorias importantes para tornar a aplicação mais robusta, escalável e preparada para a entrega final.

O roadmap definido busca aplicar os conceitos estudados durante o semestre de maneira progressiva, respeitando as necessidades e o escopo do Projeto Integrador.

---

**Projeto Integrador — EcoMap**

