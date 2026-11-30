# Avaliação de desempenho 180° sem login, no Google Workspace

**Formulário dinâmico por cargo, base central em planilha e painel de RH com discrepância, calibração e evolução por ciclo. Feito com Google Sheets e Apps Script, sem software novo para comprar.**

> **Sobre este case.** O sistema foi criado para uma organização de saúde e implantado no ambiente Google dela. Esta é uma **versão generalizada**: a organização, os cargos, as competências, os nomes e os números são **fictícios**, e todas as telas foram geradas a partir desses dados de demonstração. O código-fonte fica em um repositório privado.

![Painel do RH: adesão sobre o quadro previsto](img/01-painel-adesao.png)

## Sumário

1. [Resumo executivo](#resumo-executivo)
2. [O problema](#o-problema)
3. [A solução](#a-solução)
4. [Telas](#telas)
5. [Como a informação flui](#como-a-informação-flui)
6. [Regras de negócio](#regras-de-negócio)
7. [Decisões de arquitetura](#decisões-de-arquitetura)
8. [Governança, segurança e privacidade](#governança-segurança-e-privacidade)
9. [Qualidade](#qualidade)
10. [Resultados e impacto](#resultados-e-impacto)
11. [Limitações e próximos passos](#limitações-e-próximos-passos)
12. [Tecnologias](#tecnologias)
13. [Competências demonstradas](#competências-demonstradas)
14. [Contato](#contato)

## Resumo executivo

| | |
| --- | --- |
| **Desafio** | Fazer uma avaliação 180° (autoavaliação + avaliação da liderança) com uma equipe sem e-mail corporativo, terceirizada e com alta rotatividade, e dar ao RH uma leitura confiável do resultado |
| **Solução** | Formulário web sem login que se monta pelo cargo, planilha como base central e painel de RH com indicadores, discrepância, calibração dos avaliadores e relatório individual de feedback |
| **Público** | RH (análise e conversa de feedback), lideranças (avaliam a equipe) e profissionais (autoavaliação) |
| **Como roda** | Google Sheets + Google Apps Script (dois Web Apps: formulário aberto com código de acesso e painel restrito ao domínio) |
| **Entrega** | Sistema completo: base modelo, formulário, consolidação automática, alertas por e-mail, painel com 6 abas e PDF de feedback por pessoa |

## O problema

- **Quem avalia não tem conta corporativa.** A maior parte da equipe não tem e-mail institucional, então não dá para identificar as pessoas pelo login.
- **A equipe muda o tempo todo.** Com alta rotatividade, uma lista fechada de colaboradores fica velha antes do fim do ciclo.
- **Cada cargo tem a sua matriz de competências.** São 10 cargos em duas áreas, com pesos diferentes por grupo de competências e um fluxo hierárquico de quem avalia quem.
- **Nota sozinha não basta.** O RH quer comparar a visão da pessoa com a da liderança para levantar hipóteses sobre problemas organizacionais (expectativas pouco claras, feedback insuficiente, critérios diferentes entre gestores).
- **Consolidar à mão não escala.** Sem uma ferramenta própria, juntar respostas, calcular notas ponderadas e acompanhar a adesão durante o ciclo dependeria de trabalho manual em planilhas.

## A solução

O profissional entra pelo link, digita o código do ciclo, escolhe área, cargo e turno e se identifica pelo **nome completo**. O formulário é montado a partir do cargo. Quem tem equipe também avalia o nível imediatamente abaixo, digitando o nome do liderado ou escolhendo um nome já registrado. Cada envio cai na planilha, e uma consolidação automática gera as abas de resultado e alimenta o painel.

**Perguntas que o produto responde**

- Quantos do quadro previsto já fizeram a autoavaliação e quantos já foram avaliados? Quanto falta em cada cargo?
- Qual é a distribuição das faixas de desempenho sobre o quadro, e onde estão os maiores gaps?
- Onde a autoavaliação se descola da avaliação do gestor? Em que cargos, grupos e competências?
- Algum avaliador dá sempre a mesma nota, é leniente demais ou preenche rápido demais?
- Quais competências são marcadas como "Não se aplica", o que pode indicar atribuições pouco claras?
- Como uma pessoa evoluiu de um ciclo para o outro, e o que conversar com ela no feedback?

## Telas

Todas as telas abaixo usam dados fictícios.

**Adesão sobre o quadro previsto.** Mostra quanto do quadro já respondeu, quanto falta por cargo e alertas de cadastro: cargo sem quadro, mais pessoas registradas que o previsto e nomes parecidos para conciliar.
![Adesão](img/01-painel-adesao.png)

**Desempenho oficial.** Faixas de desempenho sobre o quadro, nota média por cargo e grupo de competências, competências marcadas como "Não se aplica" e evolução da nota média por ciclo.
![Desempenho](img/02-painel-desempenho.png)

**Discrepância autoavaliação × gestor.** Cada ponto é uma pessoa; a linha tracejada é o alinhamento perfeito. Ao lado, a classificação da discrepância por cargo.
![Discrepância](img/03-painel-discrepancia.png)

**Calibração dos avaliadores.** Dispersão das notas, concentração de notas máximas ou baixas, uso de "Não se aplica", viés da equipe e tempo de preenchimento. Os sinais são hipóteses para a reunião de calibração, não um julgamento.
![Avaliadores](img/04-painel-avaliadores.png)

**Visão individual.** Notas oficial, de autoavaliação e hipotética; a discrepância por grupo e por competência, que serve de pauta do feedback; e a evolução por ciclo. Vira PDF pelo navegador.
![Visão individual](img/05-visao-individual.png)

**Formulário.** Acesso com código e aviso de privacidade; avaliação com justificativa obrigatória e contador de caracteres. Funciona no celular.

| Acesso | Avaliação | Celular |
| --- | --- | --- |
| ![Acesso](img/06-formulario-acesso.png) | ![Avaliação](img/07-formulario-avaliacao.png) | ![Celular](img/08-formulario-celular.png) |

## Como a informação flui

![Arquitetura](img/00-arquitetura.png)

| Etapa | O que acontece | Ferramenta |
| --- | --- | --- |
| 1. Formulário | Monta as competências do cargo e exige nota (ou "Não se aplica") e justificativa em todas; guarda rascunho no aparelho | Apps Script (HtmlService), HTML/CSS/JS |
| 2. Servidor | Valida código, regras, hierarquia e nome; cadastra pessoas novas; grava em poucos segundos sob trava | Apps Script, LockService, CacheService |
| 3. Base central | Configuração mantida pelo RH e registro de cada avaliação e resposta, com log | Google Sheets |
| 4. Consolidação | A cada 10 minutos, se houve mudança: resultados, discrepância, avaliadores, adesão, conciliação | Apps Script (gatilho de tempo) |
| 5. Painel do RH | Indicadores filtráveis, visão individual e PDF de feedback | Apps Script (Web App restrito), SVG próprio |
| 6. Alertas | Falha crítica no momento do envio e resumo diário de adesão | MailApp |

## Regras de negócio

### Nota oficial, autoavaliação e "Não se aplica"

```mermaid
flowchart TD
    A[Resposta por competência] --> B{Nota 1 a 4<br>ou Não se aplica?}
    B -- Nota --> C[Entra na média ponderada<br>do grupo de competências]
    B -- Não se aplica --> D[Nota real: fica fora da conta]
    B -- Não se aplica --> E[Nota hipotética: vale 1]
    C --> F[Nota global = média dos grupos<br>ponderada pelo peso do cargo]
    D --> F
    E --> G[Nota hipotética global<br>só na visão individual]
    F --> H{Avaliação do gestor?}
    H -- Sim --> I[Nota oficial = gestor]
    H -- Cargo de topo --> J[Nota oficial = autoavaliação]
    I --> K{Falha crítica registrada?}
    J --> K
    K -- Sim --> L[Faixa: Em apuração]
    K -- Não --> M[Faixa pela aderência<br>nota ÷ nível esperado]
```

| Regra | Como funciona |
| --- | --- |
| Grupos de competências | Técnica, Comportamental, Gestão e resultados, Compromisso com a jornada; cada cargo tem o seu peso para cada grupo |
| Justificativa | Obrigatória em toda nota e em todo "Não se aplica", com mínimo de caracteres configurável |
| Parâmetros só do RH | Nível esperado, competência crítica e pesos não aparecem no formulário e nem chegam ao navegador |
| Falha crítica | Só o gestor registra; a opção aparece em todas as competências para não revelar quais são críticas; avisa o RH e não é compensada pela média |
| Discrepância | Autoavaliação − gestor, por competência; classificação por limiares configuráveis (alinhado, auto acima, auto abaixo, sem direção) |
| Adesão | Sempre sobre o quadro previsto do cargo; cargo sem quadro usa os registrados e aparece com alerta |
| Ciclos | Semestrais (1S2027, 2S2027…); a lista de pessoas recomeça e o histórico fica preservado |

### Identificação sem login

```mermaid
flowchart LR
    A[Nome digitado] --> B[Padroniza: sem acento,<br>maiúsculas, só letras]
    B --> C{Mesmo nome padronizado<br>e mesmo cargo no ciclo?}
    C -- Sim --> D[Mesma pessoa]
    C -- Não --> E{Nome parecido<br>similaridade ≥ limiar?}
    E -- Sim --> F[Sugere na hora e entra<br>na fila de conciliação do RH]
    E -- Não --> G[Pessoa nova no ciclo]
```

## Decisões de arquitetura

| Decisão | Alternativas consideradas | Por quê | Limite aceito |
| --- | --- | --- | --- |
| Nome completo como identificador | E-mail, matrícula, lista fechada | Equipe sem e-mail corporativo e com alta rotatividade | Grafias diferentes exigem conciliação; o RH tem a fila e o menu de mesclar |
| Código de acesso por ciclo | Login Google | Quem avalia não tem conta no domínio | O código pode vazar; dá para trocar no meio do ciclo e há bloqueio após várias tentativas erradas |
| Planilha como banco | Banco de dados gerenciado | Zero custo novo e o RH já domina a ferramenta | Volume pensado para centenas de pessoas por ciclo, não milhares |
| Painel próprio em Apps Script | Ferramenta de BI | Design sob medida, filtros e visão individual com PDF, acesso controlado pela mesma implantação | Os gráficos são mantidos no código |
| Trava só na gravação, recálculo separado | Uma trava para tudo | Evita a mensagem de "sistema ocupado" com muitos envios ao mesmo tempo | O painel pode mostrar dados com até 10 minutos de atraso (o RH pode recalcular na hora pelo menu da planilha) |
| Gravação pelo nome da coluna | Posição fixa da coluna | O RH pode reorganizar a planilha sem quebrar o sistema | Renomear um cabeçalho exige cuidado |

## Governança, segurança e privacidade

- **Quem vê o quê.** O formulário não mostra notas de ninguém; a lista de nomes não traz notas nem avaliador. O painel fica numa implantação restrita ao domínio, com lista de e-mails autorizados, e cada consulta vai para o log.
- **Dados mínimos.** Nome, cargo, turno e respostas. Sem CPF e sem dado sensível. Aviso de privacidade (LGPD) com ciência obrigatória e link para o material de privacidade da organização.
- **Rastreabilidade.** Toda avaliação, mescla de cadastro e anulação fica registrada no log, com motivo. Uma avaliação enviada só pode ser anulada pelo RH.
- **Separação de processos.** Uma falha crítica registrada na avaliação não substitui a apuração própria do caso.
- **Aparelhos compartilhados.** O botão "Finalizar" encerra a sessão e apaga o código do aparelho.

## Qualidade

Os testes rodam localmente, sem Google e sem rede, sobre uma simulação dos serviços do Apps Script e uma base fictícia:

- **19 testes de regras e ponta a ponta**, todos aprovados: cálculo ponderado, classificação de discrepância, faixas, "Não se aplica" (nota real × hipotética), bloqueio de avaliação duplicada, fluxo hierárquico, envio concorrente, adesão sobre o quadro, acesso ao painel e histórico entre 4 ciclos fictícios.
- **1 teste do formulário em navegador simulado (jsdom)**, aprovado: acesso, perfil, identificação, avaliação com "Não se aplica", envio e finalização.
- Os prints deste README foram gerados das demos com os mesmos dados fictícios, e conferidos um a um.

## Resultados e impacto

Não há números reais autorizados para publicação. A tabela separa o que é fato do que é demonstração e do que é benefício esperado.

| Categoria | O que dá para afirmar |
| --- | --- |
| **Observado** | Sistema implantado no ambiente da organização e testado pelo RH com preenchimentos reais de teste antes da abertura do primeiro ciclo |
| **Estimado** | Nenhuma estimativa publicada |
| **Demonstrativo** (dados fictícios) | Na demonstração: 4 ciclos, 10 cargos, quadro previsto de 70 pessoas, 437 avaliações e 142 competências na matriz |
| **Benefício potencial** | Consolidação automática no lugar da manual; adesão acompanhada durante o ciclo; pauta de feedback pronta por pessoa; calibração dos avaliadores baseada em dados |

**Como medir o impacto** em uma implantação real:
- tempo entre o fim do ciclo e o relatório consolidado, antes e depois;
- adesão sobre o quadro na última semana do ciclo, comparando ciclos;
- percentual de pessoas com conversa de feedback e PDI registrados até 30 dias após o fim do ciclo;
- variação da discrepância média autoavaliação × gestor entre ciclos, depois das ações de calibração.

## Limitações e próximos passos

- **Identificação pelo nome.** Depende de digitação consistente; homônimos no mesmo cargo exigem atenção do RH.
- **Escala.** A planilha atende bem a centenas de pessoas por ciclo. Para milhares, o caminho é migrar o registro para um banco de dados mantendo o mesmo formulário.
- **Roadmap:**
  - confirmação de identidade opcional por um dado não sensível;
  - exportação do PDI em lote;
  - comparação entre turnos com o quadro também por turno;
  - versão em inglês do formulário.

## Tecnologias

Google Apps Script (V8), HtmlService, LockService, CacheService, PropertiesService, MailApp, Google Sheets, HTML/CSS/JavaScript sem bibliotecas no navegador, gráficos em SVG próprio, Node.js + jsdom para testes, Playwright para os prints.

## Competências demonstradas

- **Produto e processos de RH:** transformar matrizes de competências e o fluxo de avaliação 180° em regras de sistema.
- **Análise de dados:** médias ponderadas, aderência, discrepância e sinais de calibração com limiares configuráveis.
- **Engenharia:** concorrência, cache e trava em plataforma com cotas; gravação resiliente a mudanças na planilha.
- **Visualização:** painel com paleta acessível, tooltips, filtros e relatório individual pronto para impressão.
- **Privacidade e governança:** dados mínimos, acesso restrito, trilha de auditoria e aviso LGPD.
- **Qualidade:** testes automatizados sem dependência de serviços externos.

## Contato

**[SEU NOME]** · [LinkedIn](https://www.linkedin.com/in/SEU-PERFIL) · [seu.email@exemplo.com](mailto:seu.email@exemplo.com)

O código-fonte fica em um repositório privado. Acesso para avaliação técnica sob pedido.

---

Texto e imagens sob licença [CC BY 4.0](LICENSE). Dados, nomes e organização são fictícios.
