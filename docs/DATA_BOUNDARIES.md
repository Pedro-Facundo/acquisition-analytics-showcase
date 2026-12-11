# Fronteiras de dados

Define o que cada domínio possui e como eles se comunicam. Sem dados reais.

```mermaid
flowchart LR
    Site[Site público] -->|eventos e captura| An[Acquisition Analytics]
    An -->|vínculos e agregados autorizados| Com[CRM Comercial]
    Infra[Infraestrutura] -.hospeda e protege.-> An
    Infra -.hospeda e protege.-> Site
    Infra -.hospeda e protege.-> Com
    An -.indicadores autorizados, futuro.-> Runa[Runa]
```

## Site público

**Possui:** conteúdo público, pontos de contato e a instrumentação mínima necessária.

**Não possui:** a lógica analítica. O site emite sinais; não os interpreta nem os persiste como histórico analítico.

## Acquisition Analytics

**Possui:** tráfego, eventos first-party, dados de mídia paga, histórico analítico, atribuição de origem, KPIs de aquisição, dashboard privado e a saúde das fontes.

**Não possui:** relacionamento comercial, carteira, oportunidades ou receita. O Analytics não é um CRM.

## CRM Comercial

**Possui:** a operação comercial a partir do momento em que um contato vira conta: relacionamento, oportunidades, vendas, recebimentos, contratos e recorrência.

**Recebe do Analytics:** apenas o vínculo de origem e os agregados necessários para fechar a atribuição comercial.

## Infraestrutura

Hospeda, monitora, protege e recupera os serviços. Não é a fonte canônica da lógica funcional de nenhum domínio.

## Runa

Pode, no futuro, consultar indicadores autorizados. Não é dependência do Analytics e não deve receber telemetria bruta como memória.

## Regras de fronteira

1. Cada dado tem um único domínio dono.
2. Dados brutos de aquisição não saem do Analytics.
3. A comunicação entre domínios usa contratos explícitos e versionados.
4. Compartilhar um indicador exige autorização expressa e finalidade clara.
5. Nenhum domínio acessa diretamente o armazenamento de outro.
