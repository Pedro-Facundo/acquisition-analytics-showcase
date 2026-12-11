# Acquisition Analytics

Acquisition Analytics é a camada de aquisição digital, tracking e inteligência de marketing do ecossistema de negócios. Ela existe para responder, com dados próprios e rastreáveis, como pessoas chegam ao site, quais fontes geram tráfego e contatos, como o funil digital se comporta e, adiante, como uma origem de aquisição se relaciona com uma oportunidade comercial.

> *Acquisition Analytics is the acquisition-analytics layer of a larger business ecosystem: first-party tracking, long-term analytical history, source attribution and a private KPI dashboard — kept as an independent domain, separate from the public site and from the commercial CRM. This public repository is the sanitized presentation layer: production code, campaign policies, dashboards and real data are kept private. It exists to be read and evaluated (for example, by recruiters and engineers reviewing a portfolio).*

**Feedback é bem-vindo.** Comentários sobre arquitetura, privacidade ou direção podem ir em [Issues](../../issues) ou [Discussões](../../discussions). Este repositório é documentação e discussão: o código de produção é mantido separadamente.

---

## Objetivo

Concentrar em um domínio próprio tudo o que diz respeito à aquisição digital:

- tracking first-party;
- telemetria de tráfego de borda;
- dados de mídia paga;
- captura e atribuição de origem de contatos;
- histórico analítico de longo prazo;
- KPIs de aquisição;
- dashboard privado;
- qualidade, saúde e rastreabilidade das fontes de dados.

## Fronteiras de domínio

```text
Site público
  site público
  conteúdo
  captura de contato
  instrumentação mínima
        |
        v
Acquisition Analytics
  aquisição
  tracking first-party
  telemetria e mídia paga como fontes
  atribuição de origem
  KPIs e dashboard privado
        |
        v
CRM Comercial
  contas, oportunidades
  vendas e recorrência
  relacionamento

Infraestrutura  -> hospeda, monitora, protege e recupera os serviços
Runa            -> pode, no futuro, consultar indicadores autorizados
```

Cada domínio tem uma responsabilidade funcional própria. Eles se integram por contratos explícitos, não por acesso direto aos dados uns dos outros. Detalhes em [`docs/DATA_BOUNDARIES.md`](docs/DATA_BOUNDARIES.md).

## Princípios de engenharia

1. **Aquisição é um domínio próprio.** A lógica analítica não nasce nem vive no site público, mesmo que parte da instrumentação esteja nele.
2. **Tracking first-party.** A coleta acontece em infraestrutura sob controle do projeto, com eventos mínimos e bem definidos.
3. **Autorização e privacidade desde o desenho.** Consentimento, minimização de dados e ausência de identificação desnecessária são requisitos, não ajustes posteriores. Veja [`docs/PRIVACY_AND_TRACKING.md`](docs/PRIVACY_AND_TRACKING.md).
4. **Atribuição separada do comercial.** O Analytics mede a origem; o domínio comercial gerencia relacionamento e receita. O comercial recebe apenas vínculos e agregados necessários.
5. **Histórico próprio.** O sistema preserva sua memória analítica e não depende da janela retroativa de provedores externos.
6. **Ausência de dado não é falha automática.** O painel distingue fonte sem dados no período, coleta atrasada, erro de autenticação, erro de API, amostragem e importação parcial.
7. **Leitura antes de escrita.** Integrações com plataformas externas começam somente leitura; qualquer escrita exige decisão explícita, pré-visualização, controle de divergência e plano de reversão.

## Arquitetura

Visão em camadas — coleta, persistência analítica, atribuição e KPIs — em [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## O que é público e o que é privado

Este repositório contém apenas documentação conceitual. **Ficam privados:** o código de produção, as políticas de campanha, o dashboard, os dados reais, a configuração e a infraestrutura. Nada aqui descreve valores, números ou identificadores reais de operação.

## Licença e uso

Material proprietário, visível publicamente para avaliação. Veja [`LICENSE`](LICENSE) e [`NOTICE.md`](NOTICE.md). Para contribuir com feedback, veja [`CONTRIBUTING.md`](CONTRIBUTING.md); para a política de segurança, [`SECURITY.md`](SECURITY.md).
