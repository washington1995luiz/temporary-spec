# LibertaCred

## Especificação funcional e técnica para desenvolvimento com Vibe Coding

Versão consolidada baseada nas decisões funcionais, regras de negócio, estrutura de telas e integrações definidas no projeto.

> Objetivo: entregar ao desenvolvedor um documento claro o suficiente para construir o produto com Vibe Coding, mantendo foco em rotas, entidades, estados, regras, componentes e critérios de aceite.

---

# 1. Visão geral do produto

A LibertaCred é uma plataforma operacional para análise de oportunidades de regularização financeira com foco em clientes do mercado imobiliário.

O fluxo central é:

- identificar clientes elegíveis,
- conectar Open Finance,
- analisar risco,
- estimar potencial de ganho,
- acompanhar o caso até sua conclusão comercial.

A tela inicial deve ser gerencial, com visão consolidada do funil e das oportunidades.

A tela de Oportunidades deve concentrar listagem, cadastro e edição rápida.

As telas de detalhe do cliente devem ficar separadas da navegação principal e conter análise aprofundada.

A tela de Configurações deve permitir administrar regras operacionais, integrações e templates de comunicação.

---

## 1.1 Objetivos de negócio

- Centralizar o pipeline de oportunidades elegíveis para negociação de dívida.
- Automatizar a coleta e o uso de dados financeiros via Open Finance.
- Apoiar a decisão operacional do analista com indicadores, score e mitigadores.
- Controlar o potencial de ganho com base no percentual de comissão configurável.
- Padronizar notificações por e-mail e WhatsApp a partir de eventos do sistema.

---

## 1.2 Premissas de desenvolvimento com Vibe Coding

- O sistema deve ser construído por módulos independentes, com telas, entidades e ações desacopladas.
- Cada tela deve ter componentes bem definidos, com estados explícitos de loading, sucesso, erro e vazio.
- O projeto deve ser orientado a CRUD, filtros, automações e componentes reutilizáveis.
- O documento deve servir como base para geração assistida de código, prompts de implementação e validação funcional.

---

# 2. Arquitetura de navegação

## 2.1 Navegação principal

O menu lateral principal da aplicação deve permanecer fixo em todas as telas gerenciais com:

- fundo azul escuro,
- marca LibertaCred,
- e os seguintes itens:

- Dashboard
- Oportunidades
- Configurações

---

## 2.2 Separação entre telas gerenciais e telas de detalhe

### Telas gerenciais

- Dashboard
- Oportunidades
- Configurações

### Telas de detalhe do cliente

- Resumo
- Score
- Financeiro
- Categorias
- Mitigadores

As telas de detalhe devem ser acessadas pelo botão “Ver detalhes” a partir da lista de oportunidades.

Nas telas de detalhe, a navegação principal continua visível, mas o foco do conteúdo muda para a oportunidade selecionada.

---

## 2.3 Rotas sugeridas

| Rota | Finalidade |
|---|---|
| `/dashboard` | Dashboard gerencial de oportunidades |
| `/oportunidades` | Lista + cadastro/edição de oportunidades |
| `/oportunidades/:id/resumo` | Resumo executivo do cliente/oportunidade |
| `/oportunidades/:id/score` | Análise de score e racional |
| `/oportunidades/:id/financeiro` | Visão financeira detalhada |
| `/oportunidades/:id/categorias` | Despesas por categoria e subcategoria |
| `/oportunidades/:id/mitigadores` | Plano de mitigação e economia potencial |
| `/configuracoes` | Administração das regras e integrações |

---

# 3. Entidades principais

## 3.1 Oportunidade

| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid | Identificador único da oportunidade |
| nome | string | Nome do cliente |
| cpf | string | CPF com máscara e persistência sem máscara opcional |
| empreendimento | string | Empreendimento de interesse |
| status_open_finance | enum | Conectado ou Desconectado |
| status_analise | enum | Status operacional do caso |
| valor_divida | decimal | Valor da dívida; no dashboard gerencial não deve ultrapassar R$ 2.500,00 |
| valor_imovel | decimal | Valor do imóvel |
| valor_avaliacao | decimal | Base para cálculo do potencial de ganho |
| potencial_ganho | decimal calculado | valor_avaliacao x percentual_comissao_configurado |
| created_at | datetime | Data de criação |
| updated_at | datetime | Data de atualização |

---

## 3.2 Dados do cliente

Na tela de Oportunidades, o formulário deve apresentar primeiro os dados do cliente e depois os dados do pré-cadastro da oportunidade.

### Campos

- Nome
- CPF
- Estado Civil
- Profissão
- RG
- Data de Nascimento
- Email
- Telefone 1
- Telefone 2
- Endereço
- Logradouro
- Cidade
- País de Origem
- CEP
- Status Open Finance
- Link Open Finance

---

## 3.3 Dados do pré-cadastro da oportunidade

- Condição da aprovada
- Data Cadastro
- Empreendimento
- Bloco/Unidade
- Corretor
- Imobiliária
- Valor Avaliação
- Valor do Imóvel
- Valor Aprovado
- Valor Subsídio
- Valor do FGTS
- Total
- Prazo
- Tabela
- Prazo de financiamento
- Valor Prestação
- Carta Crédito
- Saldo devedor
- Renda mensal bruta
- Renda familiar bruta
- Intenção de Compra
- Vencimento da aprovação
- Valor da dívida

---

## 3.4 Status da análise (configuráveis)

- Reprovado
- Aprovado
- Em Análise
- Venda Realizada
- Venda não realizada
- Inadimplente

---

# 4. Regras de negócio

## 4.1 Potencial de ganho

O potencial de ganho deve ser calculado com base no percentual de comissão configurado na tela de Configurações.

### Fórmula

genui{"math_block_widget_always_prefetch_v2":{"content":"Potencial\ de\ ganho = Valor\ Avalia\c{c}\~ao \times Comiss\~ao\ (\%)"}}

O percentual padrão apresentado nas telas é 2,5%, mas deve ser editável pelo administrador.

---

## 4.2 Elegibilidade da dívida na visão gerencial

No dashboard de oportunidades, o valor da dívida do cliente exibido na grade deve respeitar o limite operacional de até R$ 2.500,00.

Registros acima desse limite podem ser:

- bloqueados no cadastro,
- sinalizados,
- ou filtrados,

conforme decisão técnica da implementação.

---

## 4.3 Open Finance

O cadastro deve exibir o campo “Status Open Finance” com os estados:

- Conectado
- Desconectado

Esse status será alimentado externamente por código, não por edição manual do usuário comum.

O botão “Link Open Finance” deverá acionar uma URL externa para conexão do cliente com Open Finance.

---

## 4.4 Estado operacional do caso

O status do caso deve poder ser alterado pelo analista ao longo do funil.

O histórico de mudança de status deve ser persistido para auditoria.

Mudanças de status podem disparar notificações por:

- e-mail,
- WhatsApp,
- ou ambos,

 dependendo da configuração por evento.

---

# 5. Especificação das telas

## 5.1 Dashboard

### Objetivo

Visão gerencial da operação, sem aprofundamento por cliente.

### Indicadores principais

- Quantidade de oportunidades
- Valor total em avaliação
- Potencial de ganho
- Open Finance conectados
- Em análise

### Funcionalidades

- Área de visão geral do funil com estágios da operação.
- Tabela de oportunidades recentes com botão “Ver detalhes”.
- Filtros adequados à visão gerencial:
  - empreendimento,
  - status Open Finance,
  - status da análise,
  - corretor/imobiliária,
  - faixa de dívida.

### Componentes obrigatórios do Dashboard

- Menu lateral azul escuro com Dashboard, Oportunidades e Configurações.
- Busca global por cliente, CPF ou empreendimento.
- Cards de KPI com dados numéricos e apoio visual.
- Tabela resumida de oportunidades.
- Paginação e estados de tabela.

---

## 5.2 Oportunidades

### Objetivo

Listar, cadastrar, editar e acessar os detalhes das oportunidades.

### Estrutura

A tela deve combinar:

- lista/tabela à esquerda,
- formulário de cadastro/edição à direita.

O nome da seção é:

- Oportunidades

não:

- Clientes.

### Colunas da tabela

- Nome
- CPF
- Empreendimento
- Open Finance
- Análise
- Valor da dívida
- Valor do imóvel
- Ações

### Ações obrigatórias

- Editar
- Ver detalhes

### Requisitos do formulário

O formulário deve suportar o mesmo layout para:

- novo cadastro,
- edição.

### Ações principais da tela

- Nova oportunidade
- Cancelar
- Salvar rascunho
- Salvar oportunidade
- Editar
- Ver detalhes
- Link Open Finance

---

## 5.3 Detalhes do cliente

### Objetivo

Exibir o dossiê analítico completo de uma oportunidade específica.

### Cabeçalho

Exibir:

- nome do cliente,
- CPF,
- empreendimento,
- status Open Finance,
- status da análise,
- ações.

### Cards superiores

- Score de risco
- Score financeiro
- Valor da dívida
- Valor do imóvel
- Valor de avaliação
- Potencial de ganho
- Status do caso

### Navegação interna por abas

- Resumo
- Score
- Financeiro
- Categorias
- Mitigadores

### Resumo

- Resumo executivo
- Decisão recomendada
- Principais sinais
- Confiança da análise
- Histórico e status do caso

### Score

- Score de risco
- Score financeiro
- Composição dos blocos de score
- Métricas avaliadas
- Fatores positivos
- Fatores de alerta

### Financeiro

- Renda mensal
- Despesas mensais
- Capacidade de pagamento
- Empréstimos
- Aluguel
- Melhor dia para pagamento/cobrança
- Sustentação 60 dias

### Categorias

- Despesas por categoria
- Valores mensais
- Percentual de comprometimento
- Subcategorias
- Classificação entre essenciais e discricionárias
- Insights e oportunidades de ajuste

### Mitigadores

- Mitigadores sugeridos
- Plano de ajuste financeiro
- Economia potencial total
- Score pós-mitigação
- Recomendação operacional

---

## 5.4 Configurações

### Objetivo

Administrar regras operacionais, integrações e comunicação automática.

### Configuração financeira

- percentual de comissão que alimenta o cálculo do potencial de ganho.

### Status do analista

- cadastro,
- edição dos status operacionais da análise.

### Integração de e-mail via Resend

- API key,
- remetente,
- nome do remetente,
- reply-to,
- teste de envio,
- salvar.

### Integração de WhatsApp

- nome da integração,
- webhook/endpoint,
- token,
- número remetente,
- instância/canal,
- teste de mensagem,
- salvar.

### Eventos elegíveis para notificações

Matriz de eventos com toggles independentes para:

- enviar e-mail,
- enviar WhatsApp,
- ativar/desativar o evento.

### Templates de notificações

Abas separadas para:

- templates de e-mail,
- templates de WhatsApp,

com editor e variáveis dinâmicas.

---

# 6. Notificações e automações

## 6.1 Eventos elegíveis

- Open Finance conectado
- Open Finance desconectado
- Oportunidade cadastrada
- Análise aprovada
- Análise reprovada
- Venda realizada
- Venda não realizada
- Cliente marcado como inadimplente
- Lembrete de pendência documental

---

## 6.2 Comportamento esperado dos eventos

Cada evento deve possuir três controles independentes:

- Enviar e-mail
- Enviar WhatsApp
- Ativo

Quando um evento ocorrer, o sistema deve verificar a configuração e executar somente os canais habilitados.

Os templates devem ser associados ao evento correspondente.

---

## 6.3 Variáveis dinâmicas sugeridas para templates

```handlebars
{{nome_cliente}}
{{status_analise}}
{{valor_divida}}
{{empreendimento}}
{{link_open_finance}}
```

---

# 7. Integrações

## 7.1 Resend

A interface deve permitir:

- configurar a API Key do Resend,
- botão de teste de envio,
- remetente,
- nome do remetente,
- reply-to.

O estado visual da integração deve mostrar se está conectada.

---

## 7.2 WhatsApp

A interface deve permitir armazenar:

- endpoint/webhook,
- token,
- número remetente,
- instância/canal.

Também deve existir botão de teste de mensagem.

O estado visual da integração deve mostrar se está conectada.

---

## 7.3 Open Finance

O sistema deve:

- receber externamente o status de conexão do Open Finance,
- disparar fluxo externo pelo botão “Link Open Finance”,
- atualizar o status da oportunidade após retorno da conexão,
- permitir eventos elegíveis para notificação.

---

# 8. Modelo de dados mínimo sugerido

| Entidade | Finalidade |
|---|---|
| usuarios | Dados dos usuários do sistema e seus perfis |
| oportunidades | Registro central do pipeline e seus dados de negócio |
| clientes | Dados cadastrais do cliente |
| historico_status | Auditoria de mudanças de status do caso |
| configuracoes_financeiras | Percentual de comissão e parâmetros globais |
| status_analista | Lista configurável de status válidos |
| integracao_email | Parâmetros de configuração do Resend |
| integracao_whatsapp | Parâmetros da integração de WhatsApp |
| eventos_notificacao | Matriz de eventos e canais habilitados |
| templates_notificacao | Templates por canal e evento |
| logs_envio | Histórico de disparos de comunicação |

---

# 9. Estados de interface que o front-end deve prever

- Loading inicial de página
- Loading de tabela
- Loading de formulário
- Estado vazio sem resultados
- Erro de carregamento
- Erro de validação por campo
- Sucesso ao salvar
- Sucesso ao testar integração
- Confirmação antes de ações críticas, quando aplicável

---

# 10. Requisitos de UX para Vibe Coding

- Componentes devem ser reutilizáveis:
  - cards,
  - badges de status,
  - inputs,
  - tabelas,
  - toggles,
  - tabs,
  - modais,
  - breadcrumbs,
  - cabeçalhos.

- As páginas devem ser montadas em blocos independentes, facilitando geração por IA e manutenção incremental.

- As labels e nomes de campos devem seguir exatamente a nomenclatura aprovada neste documento.

- Os textos de interface devem permanecer em português do Brasil.

- Os cálculos exibidos em tela devem sempre ser derivados de dados persistidos ou regras globais configuradas.

---

# 11. Critérios de aceite por módulo

## 11.1 Dashboard

- Exibe os KPIs definidos e a tabela de oportunidades recentes.
- Mantém menu lateral azul escuro consistente com o padrão visual aprovado.
- Permite busca e filtros coerentes com a visão gerencial.

---

## 11.2 Oportunidades

- Permite criar e editar oportunidades no mesmo layout.
- Exibe tabela com as colunas corretas.
- Inclui os campos Valor da dívida e Valor do Imóvel.
- Exibe Status Open Finance e o botão Link Open Finance.

---

## 11.3 Detalhes do cliente

- Permite navegação por:
  - Resumo,
  - Score,
  - Financeiro,
  - Categorias,
  - Mitigadores.

- Exibe o dossiê analítico de forma consistente com os dados calculados.
- Suporta alteração do status do caso e histórico operacional.

---

## 11.4 Configurações

- Permite alterar o percentual de comissão.
- Permite cadastrar e editar status do analista.
- Permite configurar Resend e WhatsApp com testes de integração.
- Permite habilitar eventos por canal.
- Permite criar e salvar templates de e-mail e WhatsApp.

---

# 12. Recomendação de implementação

Para Vibe Coding, a recomendação é desenvolver em camadas:

1. design system,
2. layout base,
3. rotas principais,
4. CRUD de oportunidades,
5. telas de detalhe,
6. engine de configuração,
7. motor de notificações,
8. integrações externas.

Cada etapa deve ser validada visualmente e funcionalmente antes da próxima.

### Etapas sugeridas

- Etapa 1: layout base + navegação + design system
- Etapa 2: Dashboard gerencial
- Etapa 3: Oportunidades com listagem e formulário
- Etapa 4: Detalhamento do cliente por abas
- Etapa 5: Configurações operacionais e de integração
- Etapa 6: automações de notificação e testes integrados

---

# 13. Fora do escopo imediato

- App mobile nativo
- Gestão financeira contábil completa
- BI avançado fora do dashboard operacional
- Automação de assinatura contratual
- Módulo completo de permissões finas, caso não seja prioridade inicial

---

# 14. Entrega esperada do desenvolvedor

- Aplicação web responsiva com fidelidade ao padrão visual aprovado.
- Rotas, entidades e integrações documentadas no código.
- Persistência dos dados principais.
- Validações mínimas de formulário.
- Cálculo de potencial de ganho baseado na configuração financeira.
- Disparo condicional de notificações por evento e canal.
- Pronto para evolução incremental orientada por IA.

