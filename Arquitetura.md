# **Desenho Arquitetural para o Sistema de Clínica de Enfermagem**

## **1. Visão Geral da Arquitetura**
A arquitetura proposta é **baseada em microsserviços**, com foco em **segurança, escalabilidade e desempenho**. Utilizaremos um **API Gateway** para roteamento e segurança, **cache distribuído** para melhorar a performance e **mecanismos de auditoria e criptografia** para conformidade com a LGPD.

---

## **2. Diagrama de Componentes**

```
┌───────────────────────────────────────────────────────────────────────────────┐
│                                **Cliente (Frontend)**                         │
│   - Aplicação React (Web e Mobile)                                            │
└───────────────────────────────┬───────────────────────────────────────────────┘
                                │ (HTTPS / WebSocket)
                                ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                             **API Gateway (Spring Cloud Gateway)**            │
│   - Roteamento de requisições                                                 │
│   - Autenticação/Autorização (JWT + OAuth2)                                   │
│   - Rate Limiting (Prevenção de DDoS)                                         │
│   - Load Balancing                                                            │
└───────────────┬───────────────┬───────────────┬───────────────────────────────┘
                │               │               │
                ▼               ▼               ▼
┌───────────────┴───┐ ┌─────────┴─────────┐ ┌───┴─────────────────┐
│ **Serviço de      │ │ **Serviço de      │ │ **Serviço de        │
│  Autenticação**   │ │  Agendamento**    │ │  Prontuário (PEP)** │
└───────────────┬───┘ └─────────┬─────────┘ └───┬─────────────────┘
                │               │               │
                ▼               ▼               ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                             **Message Broker (Kafka)**                        │
│   - Eventos de agendamento (RF09 - SMS/E-mail)                                │
│   - Logs de auditoria (RNF03)                                                 │
└───────────────────────────────┬───────────────────────────────────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                             **Banco de Dados (PostgreSQL)**                   │
│   - Dados transacionais (Pacientes, Agendamentos, PEP)                        │
│   - Replicação para alta disponibilidade                                      │
└───────────────────────────────┬───────────────────────────────────────────────┘
                                │
                                ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                             **Cache (Redis)**                                 │
│   - Cache de consultas frequentes (Agenda, PEP)                               │
│   - Session Storage para tokens JWT                                           │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

## **3. Detalhamento dos Componentes**

### **3.1 API Gateway (Spring Cloud Gateway)**
- **Função:** Centraliza o roteamento, segurança e otimização das requisições.
- **Segurança:**
  - **Autenticação via JWT + OAuth2** (validação de tokens).
  - **Rate Limiting** (evita abuso de endpoints).
  - **CORS Policy** (restrição de origens não autorizadas).
- **Balanceamento de Carga:** Distribui requisições entre instâncias dos microsserviços.

### **3.2 Microsserviços**
Cada módulo funcional é um microsserviço independente:
- **Serviço de Autenticação:** Gerencia login, RBAC e recuperação de senha.
- **Serviço de Agendamento:** Controla agendas, confirmações e cancelamentos.
- **Serviço de PEP:** Gerencia prontuários, anexos e prescrições.

### **3.3 Banco de Dados (PostgreSQL)**
- **Criptografia:** Dados sensíveis (CPF, histórico médico) criptografados em repouso (AES-256).
- **Backup Automático:** Rotinas diárias (RNF02).
- **Índices Otimizados:** Para consultas rápidas em agendas e PEP (RNF07).

### **3.4 Cache (Redis)**
- **Redução de Latência:** Cache de consultas frequentes (ex.: agenda do dia).
- **Invalidation Strategy:** Atualização automática quando dados são modificados.
- **Session Storage:** Armazena tokens JWT para validação rápida.

### **3.5 Kafka (Mensageria)**
- **Eventos Assíncronos:** Envio de SMS/e-mail (RF09) sem bloquear a UI.
- **Auditoria:** Logs de acesso (RNF03) enviados para um tópico dedicado.

---

## **4. Fluxo de Requisição Segura**
1. **Cliente** → **API Gateway** (com token JWT).
2. **Gateway** valida token → encaminha para o microsserviço correto.
3. **Microsserviço** consulta **Redis** antes de acessar o banco.
4. Se necessário, persiste no **PostgreSQL** e publica eventos no **Kafka**.
5. **Kafka** dispara notificações (SMS/e-mail) e registra logs.

---

## **5. Considerações de Segurança**
- **TLS/SSL:** Todas as comunicações são criptografadas (HTTPS).
- **JWT Expiration:** Tokens de curta duração (30min) + refresh tokens.
- **SQL Injection Prevention:** Uso de prepared statements (Spring Data JPA).
- **Rate Limiting:** Limite de requisições por usuário/IP.

---

## **6. Escalabilidade**
- **Horizontal Scaling:** Microsserviços podem ser replicados em containers (Docker + Kubernetes).
- **Redis Cluster:** Cache distribuído para alta disponibilidade.
- **PostgreSQL Replication:** Leituras escaláveis com réplicas.

---