# 🌱 EcoMap

**Projeto Integrador — Diagnóstico Técnico e Arquitetural do Back-End**

**Equipe:**
- André Paulo Feitosa
- Kaio Castro Zambon

**Repositório:** https://github.com/kazinmm/ecomap

## 1. Sobre o projeto

O EcoMap é uma aplicação web que facilita a localização de pontos ecológicos em Anápolis, apresentando locais de coleta e descarte em um mapa interativo.

O objetivo é facilitar o acesso a informações sobre esses locais e incentivar práticas sustentáveis.

## 2. Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Java 25 | Desenvolvimento do Back-End |
| Spring Boot | Construção da API REST |
| Maven | Gerenciamento do projeto |
| HTML, CSS e JavaScript | Desenvolvimento do Front-End |
| Leaflet | Mapa interativo |
| OpenStreetMap | Dados cartográficos |

## 3. Arquitetura do Back-End

O Back-End foi desenvolvido em Java com Spring Boot, utilizando uma estrutura organizada em três componentes:

- **Controller:** recebe as requisições HTTP.
- **Service:** disponibiliza os dados dos pontos ecológicos.
- **Model:** define os atributos de cada ponto.

A comunicação com o Front-End acontece por meio de uma API REST.

**Endpoint disponível:**

`GET /api/pontos`

A API retorna os pontos ecológicos em formato JSON. Atualmente, são disponibilizados três locais cadastrados no Service.

## 4. Funcionalidades

- Mapa interativo com Leaflet e OpenStreetMap.
- Exibição dos pontos ecológicos cadastrados.
- Localização do usuário pelo navegador.
- Ordenação dos pontos pela distância aproximada.
- Exibição de endereço e informações dos locais.
- Consulta dos dados por meio da API REST.

## 5. Matriz de Mapeamento de Conceitos

| Conceito | Status | Aplicação no EcoMap |
|---|---|---|
| 1. Arquitetura REST | [X] Já Utilizado | API REST com endpoint `GET /api/pontos` e retorno JSON. |
| 2. Semântica HTTP | [X] Já Utilizado | Requisições GET e retorno HTTP 200 nas consultas bem-sucedidas. |
| 3. Integração e CORS | [X] Já Utilizado | Integração por `fetch()` e configuração `@CrossOrigin(origins = "*")` no Controller. |
| 4. Clean Code e Camadas | [X] Já Utilizado | Separação entre Controller, Service e Model, com injeção de dependência. |
| 5. Persistência de Dados | [X] Vamos Utilizar | Os pontos são disponibilizados pelo Service. A persistência será feita com banco relacional e JPA/Hibernate. |
| 6. Hash de Senhas e JWT | [X] Não se Aplica | O sistema possui consulta pública, sem autenticação de usuários. |
| 7. RBAC e IDOR | [X] Não se Aplica | Não existem áreas privadas ou perfis de usuários na aplicação atual. |
| 8. OpenAPI / Swagger | [X] Vamos Utilizar | Planejada a documentação dos endpoints da API. |
| 9. Docker | [X] Vamos Utilizar | Planejada a conteinerização da aplicação. |
| 10. Observabilidade | [X] Vamos Utilizar | Planejada a implementação de monitoramento e health checks. |

## 6. Desafio Técnico

Durante o desenvolvimento, foi considerada a utilização da API do Google Maps para localizar pontos ecológicos. Entretanto, essa alternativa poderia gerar custos após o limite de utilização.

Para manter o projeto acessível e evitar essa dependência, optamos por utilizar Leaflet e OpenStreetMap na construção do mapa interativo.

## 7. Considerações finais

O EcoMap já possui uma API REST integrada ao Front-End e um mapa interativo com recursos de localização e visualização de pontos ecológicos.

A estrutura atual permite demonstrar a comunicação entre as tecnologias e aplicar conceitos de arquitetura, integração e desenvolvimento Back-End estudados durante o semestre.

---

**Projeto Integrador — EcoMap**
