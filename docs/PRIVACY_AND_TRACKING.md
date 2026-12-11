# Privacidade e tracking first-party

Princípios conceituais. Não descrevem configuração, identificadores ou implementação reais.

## Por que first-party

Coletar em infraestrutura sob controle do projeto reduz a dependência de terceiros, melhora a qualidade e a rastreabilidade dos dados e permite aplicar regras de privacidade de forma consistente em um só lugar.

## Princípios

### Consentimento

A coleta que depende de consentimento só ocorre depois dele. A ausência ou a retirada de consentimento é respeitada e registrada como estado, nunca contornada.

### Minimização

Coleta-se apenas o que responde a uma pergunta de aquisição definida. Se um dado não tem uso analítico claro, ele não é coletado.

### Sem identificação desnecessária

Eventos de navegação não carregam dados pessoais. Identificadores técnicos são pseudônimos, de escopo limitado e prazo definido. Dados de contato ficam restritos ao fluxo de captura e não circulam pela telemetria.

### Separação de camadas

Telemetria bruta permanece no Analytics. Domínios vizinhos recebem somente vínculos e agregados autorizados. Sistemas de memória ou assistentes nunca recebem telemetria bruta.

### Retenção definida

Cada categoria de dado tem prazo de retenção e regra de descarte. Histórico de longo prazo privilegia dados agregados e anonimizados.

### Acesso restrito

O painel é privado, com autenticação e menor privilégio. Segredos e credenciais nunca vivem junto do código ou da documentação.

### Transparência

O usuário final é informado sobre o que é coletado e para quê. Regras e prazos são documentados internamente e revisados periodicamente.

## Fluxo de decisão de coleta

```mermaid
flowchart TD
    E[Novo sinal] --> Q1{Responde a uma pergunta definida?}
    Q1 -- não --> X[Não coletar]
    Q1 -- sim --> Q2{Exige consentimento?}
    Q2 -- sim, ausente --> X
    Q2 -- não, ou concedido --> Q3{Pode ser agregado ou pseudônimo?}
    Q3 -- sim --> C[Coletar minimizado]
    Q3 -- não --> R[Revisão de privacidade]
```
