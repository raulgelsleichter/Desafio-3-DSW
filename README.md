# Travel Agency API — Spring Boot + PostgreSQL + Spring Security

API REST para agência de viagens com autenticação JWT, autorização por perfil e persistência em banco de dados PostgreSQL.

# Arquitetura do Projeto

src/main/java/com/agencia/viagens/
├── TravelAgencyApplication.java        ← Classe principal
├── config/
│   ├── SecurityConfig.java             ← Configuração do Spring Security + JWT
│   ├── GlobalExceptionHandler.java     ← Tratamento global de erros
│   └── DataInitializer.java            ← Carga inicial de dados (usuários padrão)
├── security/
│   ├── JwtUtil.java                    ← Geração e validação de tokens JWT
│   └── JwtAuthFilter.java              ← Filtro de autenticação JWT
├── entity/
│   ├── Usuario.java                    ← Entidade + UserDetails (Spring Security)
│   ├── Perfil.java                     ← Enum de perfis de acesso
│   ├── Destino.java                    ← Entidade destino turístico
│   ├── Hotel.java                      ← Entidade hotel
│   ├── PacoteViagem.java               ← Entidade pacote de viagem
│   └── AtividadeTuristica.java         ← Entidade atividade turística
├── repository/
│   ├── UsuarioRepository.java          ← Spring Data JPA
│   ├── DestinoRepository.java
│   ├── HotelRepository.java
│   ├── PacoteViagemRepository.java     ← Inclui queries JPQL customizadas
│   └── AtividadeTuristicaRepository.java
├── service/
│   ├── AuthService.java                ← Lógica de autenticação
│   ├── UsuarioService.java             ← UserDetailsService (Spring Security)
│   ├── DestinoService.java
│   ├── HotelService.java
│   ├── PacoteViagemService.java
│   └── AtividadeTuristicaService.java
├── controller/
│   ├── AuthController.java             ← POST /api/auth/login
│   ├── UsuarioController.java
│   ├── DestinoController.java
│   ├── HotelController.java
│   ├── PacoteViagemController.java
│   └── AtividadeTuristicaController.java
└── dto/
    ├── LoginRequestDTO.java / LoginResponseDTO.java
    ├── UsuarioRequestDTO.java / UsuarioResponseDTO.java
    ├── DestinoDTO.java
    ├── HotelDTO.java
    ├── PacoteViagemDTO.java
    └── AtividadeTuristicaDTO.java

## Usuários padrão (criados na inicialização)

 Email  Senha  Perfil 
 admin@agencia.com admin123 ROLE_ADMIN 
 funcionario@agencia.com  func123  ROLE_FUNCIONARIO 
 cliente@agencia.com  cliente123  ROLE_CLIENTE 


## Fluxo de Autenticação

1. POST /api/auth/login → recebe JWT
2. Usar JWT no header: Authorization: Bearer <token>
3. Spring Security valida o token em cada requisição


## 📋 Tabela de Permissões por Perfil

 Endpoint  Método  CLIENTE  FUNCIONARIO  ADMIN 
 /api/auth/login  POST  Permitido  Permitido  Permitido 
 /api/destinos  GET  Permitido  Permitido  Permitido
 /api/destinos  POST  Negado  Permitido  Permitido 
 /api/destinos/{id}  PUT  Negado  Permitido  Permitido 
 /api/destinos/{id}  DELETE  Negado  Negado  Permitido 
 /api/hoteis  GET  Permitido  Permitido  Permitdo 
 /api/hoteis  POST  Negado  Permitdo  Permitido 
 /api/hoteis/{id}  DELETE  Negado  Negado  Permitido 
 /api/pacotes  GET  Permitido  Permitido  Permitido 
 /api/pacotes  POST  Negado  Permitido  Permitido
 /api/atividades  GET  Permitido  Permitido  Permitido
 /api/atividades  POST  Negado  Permitido  Permitido 
 /api/usuarios/**  ALL  Negado  Negado  Permitido 

## Tecnologias Utilizadas

 Tecnologia  Versão  Finalidade 
 Spring Boot  3.2.0  Framework principal 
 Spring Data JPA  3.2.0  Integração com banco de dados 
 Spring Security  3.2.0  Autenticação e autorização 
 PostgreSQL  14+  Banco de dados relacional 
 JWT (jjwt)  0.11.5  Tokens de autenticação stateless 
 Lombok  Redução de boilerplate 
 Hibernate  6.x  ORM 

