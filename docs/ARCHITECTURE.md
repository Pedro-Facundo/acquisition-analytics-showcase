# Arquitetura

Visão conceitual e de alto nível. Não descreve implementação, esquema de dados nem configuração real.

## Camadas

O sistema é organizado em quatro camadas com responsabilidades distintas. Cada camada só conhece a anterior por um contrato estável.

```mermaid
flowchart LR
    A[Coleta e tracking] --> B[Persistência analítica]
    B --> C[Atribuição]
    C --> D[KPIs e dashboard]
```

### 1. Coleta e tracking

Recebe sinais de fontes distintas e os normaliza em eventos com um formato comum:

- eventos first-party emitidos pelo site público;
- telemetria de tráfego da borda;
- dados de mídia paga, importados em modo somente leitura.

Cada coleta registra seu próprio estado (sucesso, atraso, falha de autenticação, falha de API, importação parcial), para que o painel nunca confunda "sem dados" com "coleta quebrada".

### 2. Persistência analítica

Mantém o histórico bruto e normalizado em armazenamento próprio. Princípios:

- dados brutos permanecem próximos da fonte;
- histórico local e de longo prazo, independente da retenção dos provedores;
- importações idempotentes e reprocessáveis;
- separação entre o dado bruto e o dado derivado, que sempre pode ser reconstruído.

### 3. Atribuição

Relaciona uma origem de aquisição (fonte, canal, campanha em nível conceitual) a um contato capturado. É um domínio separado do comercial: a atribuição produz um vínculo de origem, e o domínio comercial decide o que fazer com ele.

### 4. KPIs e dashboard

Calcula indicadores de aquisição a partir da camada de atribuição e os apresenta em um painel privado, com controle de acesso. O painel também expõe a saúde das fontes e a qualidade dos dados.

## Fluxo geral

```mermaid
sequenceDiagram
    participant S as Site público
    participant C as Coleta
    participant P as Persistência
    participant A as Atribuição
    participant K as KPIs / Dashboard
    participant M as Domínio comercial
    S->>C: eventos mínimos com consentimento
    C->>P: eventos normalizados
    P->>A: histórico consolidado
    A->>K: origem vinculada ao contato
    A->>M: vínculo de origem e agregados autorizados
```

## Fontes e saúde

```mermaid
flowchart TB
    F1[Eventos first-party] --> N[Normalização]
    F2[Telemetria de borda] --> N
    F3[Mídia paga - leitura] --> N
    N --> H[(Histórico analítico)]
    N --> Q[Estado de saúde por fonte]
    Q --> D[Dashboard]
    H --> D
```

## Decisões de desenho

- **Leitura primeiro.** Integrações externas são somente leitura até haver decisão explícita de escrita, com pré-visualização e reversão.
- **Contratos estreitos.** Domínios vizinhos recebem vínculos e agregados, nunca a telemetria bruta.
- **Observabilidade como requisito.** Toda fonte informa se está saudável, atrasada ou com erro.
- **Reconstruibilidade.** Dados derivados e visões do painel podem ser regenerados a partir do histórico.
- **Políticas versionadas.** Regras de campanha e de território são tratadas como configuração versionada e privada, fora desta documentação.

## Fora do escopo desta documentação

Código, esquemas, políticas de campanha, valores, métricas, infraestrutura e dados reais são privados.
