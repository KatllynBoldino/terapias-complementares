# Portal de Terapias Complementares em Saúde

**Estudo de caso · Desenvolvimento web · Katllyn Boldino**

Portal desenvolvido para uma clínica centralizar fichas de anamnese, registros de sessões e previsões de retorno. A interface foi adaptada para computador, tablet e celular.

![Protótipo do painel de atendimentos com indicadores e próximos retornos](painel-de-atendimentos.png)

## O desafio

O profissional precisava acompanhar o histórico de cada cliente em um só lugar. O assistente precisava ajudar no recebimento dos documentos, com acesso limitado às tarefas de busca e envio.

## Como o portal funciona

1. **O assistente envia a ficha.** Ele localiza o cadastro do cliente, seleciona o PDF ou Word e envia o arquivo para revisão.
2. **O profissional revisa a anamnese.** Os documentos recebidos ficam disponíveis no painel. O portal pode preencher os campos que reconhece em PDF com texto selecionável ou em Word, e o profissional confere os dados antes de salvar.
3. **A clínica acompanha as sessões e os retornos.** Cada sessão aparece em um cartão com acesso aos detalhes. O status dos retornos é atualizado automaticamente com base nas datas e nas sessões registradas.

### Anamnese e documentos

A ficha também pode ser enviada ao cliente por um link individual, para preenchimento e posterior revisão pela clínica.

![Protótipo da ficha de anamnese com opções de importação e revisão](anamnese-e-documentos.png)

### Sessões e retornos

O histórico reúne as sessões do cliente. Ao abrir um cartão, o profissional vê os detalhes do atendimento e a previsão de retorno em uma janela flutuante.

![Protótipo de um cartão de sessão com a janela de detalhes aberta](sessoes-e-retornos.png)

## Decisões de projeto

- **Acesso por função** — contas individuais com permissões diferentes para administração e envio de arquivos.
- **Interface responsiva** — navegação no topo em tablets e celulares, com os indicadores em uma coluna nas telas menores.
- **Apoio à operação** — manual ilustrado no próprio portal, histórico de alterações disponível para administradores e guia de backup.

## Minha atuação

Conduzi a criação do portal, desde o desenho das telas e dos fluxos até a configuração da aplicação e do banco de dados na Cloudflare. Testei o cadastro, o envio de fichas e o acompanhamento de um atendimento com dados fictícios, além de ajustar a navegação para telas menores.

**Tecnologias** · HTML, CSS, JavaScript, Cloudflare Workers e Cloudflare D1.

*As telas são protótipos ilustrativos com dados fictícios.*
