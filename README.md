# Mapa Técnico — EcoMap (Back-End)

*Equipe:* André Paulo Feitosa (2410315) e Kaio Castro Zambon (2310747)  
*Repositório:* https://github.com/kazinmm/ecomap  

## Matriz de Mapeamento de Conceitos

| Módulo / Conceito da Disciplina | Status no PI | Evidência ou Plano de Ação / Justificativa |
| :--- | :--- | :--- |
| *1. Padrão Arquitetural (REST / GraphQL / gRPC)* | [X] Já usou<br>[ ] Vai usar<br>[ ] N/A | Adotamos API RESTful com comunicação stateless via HTTP/JSON no endpoint GET /api/pontos (PontoEcologicoController), mantendo cliente web e servidor separados. |
| *2. Semântica HTTP (Verbos e Status Codes)* | [X] Já usou<br>[ ] Vai usar<br>[ ] N/A | Utilizamos GET em /api/pontos retornando a lista em JSON com status 200 na consulta; rotas de escrita (POST/PUT/DELETE) e tratamentos específicos de 400/404 ainda não foram implementados. |
| *3. Integração Front-End e CORS* | [X] Já usou<br>[ ] Vai usar<br>[ ] N/A | O frontend em HTML/CSS/JS com Leaflet consome http://localhost:8080/api/pontos via fetch() para renderizar os cartões e marcadores no mapa, exigindo configuração de CORS entre origens locais distintas. |
| *4. Clean Code & Arquitetura em Camadas* | [X] Já usou<br>[ ] Vai usar<br>[ ] N/A | Estruturamos o backend nos pacotes controller, model e service (PontoEcologicoController, PontoEcologico, PontoEcologicoService). A camada repository e DTOs separados entrarão junto com o banco de dados. |
| *5. Persistência de Dados (SQL / ORM / Migrations / Seed)* | [ ] Já usou<br>[X] Vai usar<br>[ ] N/A | Atualmente os registros de PontoEcologico ficam em memória no PontoEcologicoService. Na próxima etapa vamos integrar banco relacional com JPA/Hibernate, camada repository e carga inicial (seed). |
| *6. Segurança: Hash de Senhas e JWT (AuthN)* | [ ] Já usou<br>[ ] Vai usar<br>[X] N/A | No escopo atual o sistema funciona apenas como catálogo público de consulta sem cadastro ou autenticação de usuários. Caso surja painel administrativo de cadastro no próximo ciclo, avaliaremos incluir autenticação. |
| *7. Controle de Acesso: RBAC e Proteção contra IDOR (AuthZ)* | [ ] Já usou<br>[ ] Vai usar<br>[X] N/A | Não se aplica à versão atual, pois não há contas de usuário, perfis de acesso ou recursos privados por proprietário. |
| *8. Documentação Viva (OpenAPI / Swagger UI)* | [ ] Já usou<br>[X] Vai usar<br>[ ] N/A | Ainda não configuramos Swagger/OpenAPI no projeto. Vamos adicionar a dependência ao Spring Boot e documentar os contratos das rotas na próxima etapa. |
| *9. Conteinerização (Dockerfile, .dockerignore e Compose)* | [ ] Já usou<br>[X] Vai usar<br>[ ] N/A | A execução atual ocorre localmente via Maven/Spring Boot na porta 8080. Criaremos o Dockerfile e o docker-compose.yml para subir a API integrada ao banco de dados. |
| *10. Produção, Governança e Observabilidade* | [ ] Já usou<br>[X] Vai usar<br>[ ] N/A | Contamos hoje apenas com os logs padrão do Spring Boot/Tomcat no terminal local. Na evolução do projeto incluiremos endpoint de health check, tratamento global de exceções e deploy em nuvem. |
