---
sidebar_position: 1
title: Modelo de negócio do módulo Seleção
description: Como o módulo Seleção funciona — configuração, publicação e inscrição, cotas e coleta de dados do candidato. Visão geral de negócio, base para refinamento de requisitos e homologação.
---

# Modelo de negócio do módulo Seleção

Documento de referência funcional para Análise de Requisitos — como o sistema funciona, como se configura um processo seletivo, como as cotas são atendidas e como os dados do candidato são coletados.

Uni+ · Sistema Unificado Unifesspa · Módulo Seleção. Escopo da entrega atual: configuração e publicação; a inscrição é capacidade prevista pelos requisitos do módulo Seleção.

> Esta página é a **visão geral de negócio** do módulo. Para comportamento já implementado, o código mergeado no `uniplus-api` é a fonte de verdade; para requisitos e regras de negócio, o registro estruturado versionado no portal é a fonte canônica conforme ADR-0002. A documentação narrativa sintetiza essas fontes. Os catálogos rastreáveis vivem em páginas dedicadas: o [domínio e as modalidades](../dominio/index.mdx), as [regras de negócio institucionais](../regras-negocio/conceitos.mdx) e a [tabela de requisitos](../requisitos/index.mdx) (`UNI-REQ`). Os pontos ainda em aberto estão identificados na seção **Questões em refinamento**.

## Como ler este documento

Este texto descreve o comportamento de negócio do sistema em linguagem corrente, sem termos de programação. As regras estão organizadas por assunto e, ao final, consolidadas em um catálogo. Cada regra aponta o requisito com código estável (`UNI-REQ-NNNN`, por exemplo `UNI-REQ-0046`) para facilitar referência futura em reuniões, editais e homologação. As situações são classificadas como Entrega atual (objeto desta entrega), Fundação (base estrutural) ou Etapa futura (prevista para etapas seguintes).

## Questões em refinamento

Durante a revisão deste documento, foram identificadas questões de negócio que precisam de decisão do Product Owner, com validação jurídica, antes de virarem requisito fechado. Não são erros de redação — são questões de negócio ainda em aberto:

- Quantas cotas o candidato ocupa ao mesmo tempo. Há duas camadas que precisam ser conciliadas por interpretação, não uma contradição. A **derivação** (seção 7.5, `UNI-REQ-0076`, já implementada) produz o **conjunto** de modalidades a que o candidato é elegível — normalmente várias (por exemplo, cota de cor/raça e cota de renda juntas). O registro da **inscrição** (`UNI-REQ-0025`, "concorrência dupla na inscrição", ainda não implementado — não há agregado de inscrição) fala em registrar "no máximo uma de cada papel" (um papel de ampla, um de reservada), no espírito da Lei 14.723/2023. Essa cardinalidade não limita o conjunto derivado. Falta definir, quando a inscrição for construída, como o papel reservado se relaciona com ele: um único código reservado, ou uma referência ao conjunto. A [Decisão sobre a representação reservada](../requisitos/index.mdx) está proposta para deliberação do PO, com validação jurídica, antes da implementação de UNI-REQ-0025.
- Documento condicionado a cor/raça para quem não é de escola pública. Decidido pelo PO em 06/10/2026: a autodeclaração de cor/raça é coletada de todos os candidatos, no conjunto básico (`UNI-REQ-0151`), e uma exigência de documento que dependa dela alcança também quem não é de escola pública.

---

## 1. O que é o Uni+ e o módulo Seleção

O Uni+ (formalmente Sistema Unificado Unifesspa) é a plataforma que unifica os processos institucionais da Universidade Federal do Sul e Sudeste do Pará. O primeiro módulo é o de Seleção, que gerencia o ciclo de vida completo dos processos seletivos: da configuração do processo seletivo à publicação dos resultados.

A plataforma foi concebida para crescer além dos processos seletivos. Módulos futuros (auxílio estudantil, projetos de pesquisa, ingresso) reaproveitarão as mesmas capacidades de base — processo seletivo, recurso, avaliação e análise de documentos —, de modo que cada nova necessidade nasça de um modelo já existente, sem reescrever regras.

> Princípio orientador: tudo o que muda de um processo para outro — quais cotas existem, quais documentos são exigidos, quais perguntas o candidato responde, quais etapas têm nota — é configuração, e não regra fixa embutida no sistema. Um novo tipo de processo seletivo deve poder ser criado configurando o sistema, sem desenvolvimento de software. Este é o critério de projeto mais importante do módulo.

### O ciclo de vida do processo seletivo (seis etapas)

> Vocabulário: "processo seletivo" é o certame configurável; "edital" é o ato/documento que a publicação emite. Ver [Edital versus processo seletivo](../dominio/index.mdx#edital-versus-processo-seletivo).

- Cadastro e configuração do processo seletivo — parâmetros, etapas, pesos, cotas, cidades de prova, datas, formulários, modalidades e regras do Fator de Atenuação das Desigualdades de Acesso.
- Publicação do processo seletivo — registra o edital como ato/documento normativo e produz a versão de configuração congelada.
- Inscrição de candidatos — cadastro online e envio de documentos.
- Homologação — análise administrativa dos documentos apresentados.
- Lançamento de notas — registro de notas por etapa.
- Classificação e resultado — cálculo da nota final, desempate e publicação.

A entrega atual cobre as etapas 1 e 2 (configurar e publicar). A etapa 3, de inscrição, é uma capacidade prevista pelos requisitos do módulo Seleção, ainda sem agregado implementado. As etapas 4 a 6 são desenvolvimentos posteriores, já previstos, que reaproveitarão a configuração congelada na publicação. Este documento descreve com profundidade o escopo atual e apresenta as etapas futuras de forma resumida, para dar visão de conjunto.

## 2. Glossário de negócio

Termos usados ao longo do documento, com o sentido que têm no Uni+.

| Termo | Significado |
|---|---|
| Processo seletivo | O certame em si (por exemplo, o SiSU 2026 ou o Vestibular Indígena/Quilombola). Reúne toda a configuração: etapas, cotas, vagas, documentos e formulário. É ele que se configura, publica e retifica — os dois termos não são sinônimos. |
| Unidade responsável pelo processo | A unidade que cadastra, publica e retifica o processo seletivo, com os dados gerais, o cronograma, as datas e a unidade de cada fase (UNI-REQ-0329). |
| Unidade responsável pela fase | A unidade que conduz o trabalho interno de uma fase do cronograma, mesmo quando não é a responsável pelo processo: publica os documentos da fase, designa as bancas, julga os recursos e conduz chamada, habilitação e matrícula (UNI-REQ-0330). |
| Edital | O documento oficial emitido quando um processo seletivo é publicado — o ato que fecha e oficializa a configuração. Não é editado diretamente: uma mudança pós-publicação sai como retificação, um novo ato que aponta o edital retificado. |
| Modalidade de concorrência | A fila em que o candidato disputa a vaga: ampla concorrência, uma cota da Lei 12.711/2012 ou uma ação afirmativa institucional. Ver seção 7. |
| Ampla concorrência | A modalidade `AC`, aberta a todos os candidatos nos processos que a oferecem. Nesses processos, todo candidato concorre nela, inclusive o cotista. O Processo Seletivo para Indígena e Quilombola oferece apenas `AC_I` e `AC_Q`. |
| Cota | Reserva de vagas definida pela Lei 12.711/2012, sempre condicionada a ser egresso de escola pública, o que o sistema calcula de onde e como o candidato cursou o ensino médio (`UNI-REQ-0148`): as oito modalidades `LB_*` e `LI_*`. As dimensões declaradas (renda, cor/raça, deficiência, quilombola) **combinam-se** com a escola pública em modalidades compostas — por exemplo, escola pública, baixa renda e deficiência juntas produzem `LI_EP`, `LB_EP`, `LI_PCD` e `LB_PCD`. Ver seção 7. |
| Ação afirmativa | Reserva de vagas instituída por norma da Unifesspa (Resolução nº 967/2026 do CONSEPE), sem condição de escola pública nem de renda: `AC_PCD` para pessoa com deficiência, e `AC_I` e `AC_Q` no processo seletivo indígena e quilombola. Não é cota, e quem opta pelas cotas da lei não concorre a ela, salvo a pessoa com deficiência, que concorre também a `AC_PCD`. Ver seção 7. |
| Fator de Atenuação das Desigualdades de Acesso (FADA) | Acréscimo à nota do candidato que cumpre a base legal declarada pelo processo, como o previsto na minuta do edital de Medicina 2027 (itens 1.5 e 1.6). Cada processo declara se aplica ou não o FADA (UNI-REQ-0015, UNI-REQ-0046). O termo substitui "bônus regional", que não é mais usado; a sigla FADA aparece nos nomes técnicos (o bloco `fada` do documento congelado e da `v1`, a categoria de obrigatoriedade `FADA`, as tabelas `configuracoes_do_fada` e `bases_legais_do_fada`). |
| Dado do candidato | Qualquer informação usada para decidir o que se aplica a ele: alguns são informados por ele (autodeclarações, opções), outros são calculados pelo sistema a partir dos primeiros (ver seção 8). |
| Condição de exigência | A regra que determina de quem um documento é exigido — por exemplo, apenas de quem concorre à cota de renda. É montada a partir dos dados do candidato. |
| Fase | Momento do cronograma do processo (inscrição, homologação, habilitação etc.). Cada exigência de documento é vinculada à fase em que se aplica. |
| Versão congelada (cópia oficial) | Quando o processo seletivo é publicado, o sistema tira uma fotografia imutável de toda a configuração. A partir daí, é essa cópia — e não a configuração viva — que governa inscrições, análises e resultados. Ver seção 5. |
| Versão atual do processo | A última versão publicada do processo seletivo, correspondente ao edital ou à retificação mais recente. |
| Versão vigente num instante | A versão que valia naquela data. Permite saber qual regra valia quando algo aconteceu, mesmo que depois tenha havido retificação. |
| Retificação | A forma oficial de alterar a configuração de um processo seletivo já publicado: emite-se um novo ato que aponta o ato retificado e registra o motivo, com nova versão congelada; o ato retificado continua publicado. A configuração publicada não é editada diretamente. |
| Administrador da Unidade | Servidor que configura e publica processos dentro da unidade que administra (por exemplo, a CGA). |
| Candidato | Pessoa que preenche e envia a inscrição no portal público. |

## 3. Como o sistema funciona (visão geral)

Do ponto de vista de negócio, o módulo Seleção opera em três grandes momentos, sempre nesta ordem: primeiro Configurar o processo (em rascunho), depois Publicar o processo seletivo (que congela tudo e emite o edital) e por fim Inscrever candidatos.

Enquanto o processo está em rascunho, o administrador monta livremente toda a configuração e pode alterar qualquer parte. Nada ainda produz efeito para o candidato.

Ao publicar o processo seletivo, o sistema valida a configuração e, estando tudo conforme, oficializa e congela os parâmetros, emitindo o edital que torna a publicação pública. Desse instante em diante, a configuração viva não muda mais o que já foi publicado; qualquer alteração exige retificação (novo ato que aponta o retificado, com nova versão congelada).

Durante a inscrição, o candidato responde ao formulário do processo, indica opções de curso e responde às perguntas de cota, envia documentos e envia a inscrição. O sistema decide o que se aplica a ele sempre com base na cópia oficial congelada do processo seletivo, garantindo que a inscrição seja tratada pelas regras da versão em que foi enviada pela primeira vez, mesmo que a configuração seja alterada depois. Enquanto é rascunho, a inscrição acompanha a versão atual do processo; depois de uma retificação, quem já enviou continua na versão do seu envio, salvo se cancelar e se inscrever de novo (seção 6.2).

### Papéis (quem faz o quê)

| Papel | Responsabilidade no escopo atual |
|---|---|
| Administrador da Unidade | Configura o processo, define cotas, vagas, documentos e formulário, e publica o processo seletivo. Só atua dentro da unidade que administra. |
| Candidato | Preenche o formulário, escolhe opções de curso e responde às perguntas de cota, envia documentos e envia a inscrição no portal público. Não escolhe a modalidade diretamente — o sistema a deriva das respostas (seção 7). |

O acesso administrativo é restrito por unidade, e a unidade que vale depende da operação: quem configura, publica e retifica o processo age na unidade responsável pelo processo, e quem conduz o trabalho de uma fase (publicar os documentos dela, designar as bancas, julgar os recursos, conduzir chamada, habilitação e matrícula) age na unidade responsável por ela, sem herança entre as duas (UNI-REQ-0329 e UNI-REQ-0330). A identificação de usuários (login) é feita por um provedor de identidade institucional, com integração ao Gov.br prevista para o ambiente de produção.

## 4. Como se configura um processo seletivo

A configuração é feita pelo Administrador da Unidade enquanto o processo está em rascunho. Ela é composta por várias dimensões, que juntas descrevem integralmente o certame.

- Etapas, pesos e critérios de resultado. Definem-se as etapas pontuadas (por exemplo, prova objetiva, redação, entrevista), o peso de cada uma, os critérios de desempate e o Fator de Atenuação das Desigualdades de Acesso, quando houver. A fórmula de nota final e os critérios de desempate ficam registrados na configuração e serão aplicados na etapa de classificação.
- Modalidades de concorrência e quadro de vagas. Definem-se quais modalidades o processo oferece (ampla concorrência e as cotas aplicáveis) e o número de vagas de cada uma, por oferta de curso. Também se declara o preenchimento das vagas: a ordem em que as modalidades são ocupadas e o quadro de remanejamento, que diz para onde vai a vaga de cada modalidade que fica sem candidato (ver seção 7).
- Documentos exigidos. Para cada documento, define-se de quem é exigido (de todos, ou apenas de quem satisfaz uma condição), em que fase, se é obrigatório, qual a consequência de não apresentá-lo, a base legal que o embasa e as regras de formato, tamanho e validade. Ver seção 9.
- Formulários ligados às fases do cronograma. O processo tem quantos formulários forem necessários, cada um numa fase, obrigatório ou facultativo, a partir de modelos (`UNI-REQ-0144`). Com inscrição pelo sistema, a fase de inscrição tem ao menos um formulário obrigatório, e o envio exige todos; com resultado importado, como o do SISU, não há formulário de inscrição e os dados pessoais e socioeconômicos do arquivo valem como respostas (curso, modalidade e classificação são o contexto da convocação). O pedido de isenção da taxa é facultativo, na fase do período de isenção (que pode ser a da inscrição), para o processo que cobra taxa, com o pedido de isenção enviado pelo candidato depois da inscrição (a análise e a decisão vêm depois do envio); a habilitação tem os formulários da sua fase, exigidos a partir da fase de habilitação, e a fase sem exigência de documento nem termo não precisa de formulário, salvo a fase marcada como organizada em chamadas no cadastro de fases, que sempre tem ao menos um formulário obrigatório (UNI-REQ-0552), e exceto quando é a primeira fase depois de uma importação, caso em que o formulário obrigatório que coleta os dados básicos que faltam e a escolha do uso do nome social é sempre exigido, porque essa escolha nunca vem no arquivo; os campos dos dados básicos complementares nesse formulário são sempre obrigatórios e sem condição de exibição própria, e o processo que os deixa opcionais ou condicionados é recusado. Um formulário reaproveita respostas só de formulário obrigatório que o candidato já enviou, da mesma fase ou de fase anterior na ordem das fases (exceção: o pedido de isenção, decidido pelo envio já feito, reaproveita a resposta da inscrição mesmo ordenado antes dela, porque só abre depois desse envio, `UNI-REQ-0149`; a exigência de documento continua pela ordem derivada do cronograma). O formulário obrigatório de inscrição traz as perguntas de cota (autodeclarações, origem escolar e opções de concorrer); em todos, há campos que só aparecem, ou só são obrigatórios, em função de respostas anteriores. Ver seção 8.
- Atendimento especializado. Define-se quais condições, recursos e tipos de deficiência o processo oferece como atendimento especializado, para que o candidato possa solicitá-los na inscrição. Só o processo com aplicação de prova oferece atendimento especializado: o processo sem prova, como o que seleciona pela nota do ENEM, não o oferece, e o formulário de inscrição dele não pergunta por atendimento nem por recursos de acessibilidade (definição do PO em 23/10/2026, `UNI-REQ-0012`). O tipo de deficiência da reserva de vagas não depende da prova nem da oferta de atendimento: em qualquer processo cuja configuração ainda não foi publicada, e nos que forem publicados daqui em diante, o candidato que se declara pessoa com deficiência marca um ou mais tipos, entre todos os tipos ativos do cadastro institucional, e quem tem deficiência múltipla marca cada uma das deficiências que tem: o cadastro não tem tipo "deficiência múltipla" (definição do PO repassada pelo líder técnico em 05/12/2026, `UNI-REQ-0012`). Só o atendimento é configurado por processo, porque nem toda deficiência pode ser atendida na aplicação de uma prova (decisão do líder técnico em 23/10/2026).
- Salvar e revisar. Enquanto em rascunho, tudo permanece editável. Quando a configuração está completa e coerente, o administrador solicita a publicação.

#### Validação antes de publicar

O sistema não permite publicar um processo seletivo com configuração incoerente. Antes de oficializar, verifica automaticamente pontos como: toda exigência que pode determinar o resultado tem base legal resolvida; toda condição que **referencia modalidade ou atendimento** aponta para os que o próprio processo oferece (condições sobre outros fatos do candidato — como idade, sexo, nacionalidade ou raça — não dependem da oferta); nenhuma exigência condicional que determina resultado (com consequência que muda o resultado ou, sem consequência declarada, obrigatória) foi deixada sem condição — o que a tornaria exigida de ninguém. Se algo estiver inconsistente, a publicação é recusada com uma mensagem clara, e o administrador corrige ainda no rascunho.

## 5. Publicação do processo seletivo e o princípio do congelamento

A publicação é o ato central do módulo. É quando a configuração deixa de ser rascunho e passa a valer oficialmente, e quando o edital — o documento que a torna pública — é emitido.

> Congelamento dos parâmetros na publicação (`UNI-REQ-0019`). O congelamento ocorre por processo seletivo — ver [Edital versus processo seletivo](../dominio/index.mdx#edital-versus-processo-seletivo). Ao publicar o processo seletivo, toda a configuração é congelada em uma cópia oficial imutável, e o edital é emitido como o ato que a torna pública. Percentuais, critérios, cotas, vagas, documentos exigidos, a coleta de fatos (perguntas e suas pré-condições), as regras de derivação e as regras de cálculo passam a valer exatamente como estavam no momento da publicação. Alterações posteriores nos cadastros gerais do sistema não afetam processos seletivos já publicados — só valem para processos futuros. Isso garante duas coisas essenciais: os resultados são reproduzíveis (é sempre possível reconstruir fielmente como o processo seletivo funcionava) e ninguém pode alterar as regras de um certame em andamento.

Consequências práticas do congelamento, em linguagem de negócio:

- Imunidade após a publicação. Se, depois de publicar, alguém alterar um cadastro geral (por exemplo, a descrição de um tipo de documento ou a lista de valores de uma pergunta), o processo seletivo publicado continua funcionando como antes. A mudança só alcança processos seletivos novos.
- Alteração só por retificação. Para mudar prazo, vagas, cotas, pesos, Fator de Atenuação, documentos ou formulário de um processo seletivo já publicado, emite-se uma retificação, que registra um novo ato apontando o ato retificado, com o motivo e uma nova versão congelada; o ato retificado continua publicado. A edição direta da configuração já publicada é bloqueada (`UNI-REQ-0021`, `UNI-REQ-0022`).
- Qual versão vale em cada momento. Quando há mais de uma versão (por retificações), o sistema sabe identificar qual versão do processo seletivo — e qual edital — estava vigente em cada data, para avaliar cada ato pela regra correta da época.

> Exemplo. Um processo seletivo exige comprovante de renda com no máximo 3 meses. Após a publicação, a área administrativa altera o cadastro geral para 6 meses. Os candidatos daquele processo seletivo continuam sob a regra de 3 meses (a que valia quando ele foi publicado). Só os processos publicados depois da alteração usarão 6 meses.

## 6. Como o candidato se inscreverá

Quando for implementada, a inscrição será possível quando existir um processo seletivo publicado e vigente e o período de inscrição estiver aberto. O fluxo esperado do candidato:

- Abre a inscrição e preenche o formulário. A inscrição começa como rascunho, que usa sempre a versão do formulário da versão atual do processo e pode ser descartado pelo candidato (seção 6.2). O candidato responde às perguntas do formulário do processo, incluindo as autodeclarações de cota (ver seção 8).
- Escolhe opções de curso e responde às perguntas de cota. Indica até duas opções de curso, sendo a segunda opcional (ver seção 6.1). O candidato não escolhe a modalidade diretamente: ele concorre em ampla concorrência quando o processo a oferece e, para cada reserva, somente quando é elegível e opta por concorrer; então, o sistema calcula o conjunto de modalidades — que pode conter mais de uma reserva ao mesmo tempo. Ver concorrência dupla e cálculo de modalidades na seção 7. A futura inscrição terá, no máximo, um papel reservado de registro; essa cardinalidade não limita o conjunto derivado. A relação entre esse papel e o conjunto será definida pela decisão proposta na seção Questões em refinamento.
- Solicita atendimento especializado, se necessário e se o processo tem prova. Entre as opções que o processo oferece, o candidato pode solicitar condições, recursos ou informar tipo de deficiência. Quem declara "outra condição específica" informa qual é, em até 120 caracteres.
- Envia os documentos exigidos. Anexa os documentos que se aplicam ao seu caso. Cada arquivo passa por uma verificação de segurança (antivírus), que em condição normal leva poucos segundos, e só é aceito se passar; enquanto isso aparece como "em verificação". O arquivo recusado não é guardado e conta como não enviado (seção 6.3).
- Envia a inscrição. O sistema confere se todos os documentos obrigatórios aplicáveis ao caso do candidato estão presentes. Faltando algum, o envio é bloqueado com a indicação do que falta.
- Recebe o comprovante. Com tudo presente, a inscrição passa a enviada e o sistema emite um comprovante imutável, com o relatório dos documentos, pendências e implicações por escrito.

### Regras observadas na inscrição

| Requisito | Regra | Descrição em negócio |
|---|---|---|
| `UNI-REQ-0031` | Uma inscrição por CPF | Um mesmo CPF só pode ter uma inscrição ativa — rascunho ou enviada — por processo e nível de ensino. O registro canônico ainda contém a redação anterior que permite inscrições em níveis distintos; a confirmação posterior do PO e a reconciliação pendente estão descritas abaixo. A inscrição cancelada não conta e não impede uma nova inscrição. |
| `UNI-REQ-0032` | Nome social | Sempre que o nome for exibido — em listas, telas ou documentos —, o nome social tem prioridade absoluta sobre o nome civil. |
| `UNI-REQ-0028` | Documentos obrigatórios | A inscrição não pode ser enviada sem os documentos obrigatórios exigidos para o caso do candidato. |
| `UNI-REQ-0033` | Cancelar e refazer | O candidato pode cancelar a inscrição enviada enquanto as inscrições estiverem abertas, sabendo que, para voltar a participar, terá de fazer uma inscrição nova, do zero (seção 6.2). O cancelamento registra quem cancelou, a data e o motivo, que é opcional para o candidato. |
| `UNI-REQ-0164` | Modalidades por opção de curso | As modalidades em que o candidato concorre são calculadas e registradas por opção de curso (seção 6.1); a segunda opção é opcional (`UNI-REQ-0024`). |
| `UNI-REQ-0165` | Correção da inscrição enviada | Dentro do prazo do formulário, o candidato corrige a mesma inscrição, que gera novo comprovante a cada correção (seção 6.1; planejado, api#3264). |
| `UNI-REQ-0047` | Lista de espera | Quando o edital pede, o candidato indica na inscrição o curso para a lista de espera, e a indicação é obrigatória para enviar (UNI-REQ-0584). A inserção na lista durante a classificação é etapa futura. |

**Definição posterior sobre nível de ensino.** O UNI-REQ-0031 ainda conserva a
redação anterior que permite inscrições em níveis distintos. Posteriormente, o
PO Jairo confirmou: “Sempre do mesmo nível. Nunca misturados”. Essa é uma
definição funcional mais recente: cada processo seletivo reúne um único nível
de ensino. A confirmação está preservada no UNI-REQ-0179 e precisa ser
reconciliada com o UNI-REQ-0031 em refinamento separado. Este ajuste documental
não altera o registro canônico do UNI-REQ-0031.

> Comprovante e pendências. Mesmo após enviar, um documento não obrigatório que não foi enviado, por exemplo, gera uma pendência que fica registrada e visível na consulta da inscrição e no comprovante — sem impedir o envio. A inscrição permanece válida; a pendência apenas sinaliza algo a acompanhar. O comprovante nunca é alterado: uma reemissão gera um novo comprovante, preservando o anterior.

### 6.1 Duas opções de curso na inscrição

Quando o processo seletivo permite duas opções de curso, valem as regras abaixo (decisão do PO repassada pelo líder técnico em 19/10/2026; requisitos [`UNI-REQ-0024`](../requisitos/index.mdx) e [`UNI-REQ-0164`](../requisitos/index.mdx)).

1. **A segunda opção é opcional.** O candidato pode se inscrever só com a primeira.
2. **A segunda opção precisa ser válida.** Tem de ser uma oferta diferente da primeira (um curso em um campus e turno) do mesmo processo seletivo ([`UNI-REQ-0134`](../requisitos/index.mdx)); nos exemplos, "curso" quer dizer essa oferta. O envio exige a primeira opção quando o processo tem ofertas; o rascunho pode ficar sem. Só existe segunda opção se a primeira foi escolhida. Se o processo permite uma só opção, não há segunda.
3. **O candidato informa tudo uma única vez.** Renda, escola pública, cor/raça, deficiência e as demais informações, bem como os documentos, valem para as duas opções. O formulário e os documentos exigidos consideram os dois cursos escolhidos.
4. **As modalidades são calculadas por opção.** A elegibilidade do candidato é uma só e considera todas as modalidades que as regras de distribuição das ofertas do processo admitem, inclusive as institucionais (no PSIQ, a ação afirmativa indígena ou quilombola; [`UNI-REQ-0096`](../requisitos/index.mdx)), mas cada oferta tem a sua própria distribuição de vagas (modalidades oferecidas e quadro de vagas). A regra de aplicabilidade de cada modalidade é a mesma em todas as ofertas que a oferecem (UNI-REQ-0076). Por isso o sistema calcula e registra separadamente, para cada opção, em quais modalidades o candidato concorre: as que o direito dele permite e que a distribuição da oferta daquela opção contempla. Para decidir o que o formulário e os documentos pedem, vale a união das modalidades das opções escolhidas; ofertas que o candidato não escolheu não contam. Assim, só se pede documento de cota que vale em ao menos uma das opções escolhidas. Antes de escolher o curso, vale o conjunto do processo.
5. **O comprovante mostra as duas opções.** Traz a primeira e a segunda opção (ou "não declarada") e as modalidades em que o candidato concorre em cada uma.
6. **A segunda opção pode ser trocada ou retirada** dentro do prazo do formulário, corrigindo a inscrição já enviada ([`UNI-REQ-0165`](../requisitos/index.mdx); planejado, api#3264). É a mesma inscrição, com o mesmo número, que continua enviada: não há cancelamento nem nova inscrição. A correção pode alterar as respostas como num novo envio e passa pelas mesmas conferências do envio (campos, termos e documentos obrigatórios, regras da segunda opção); se não passar, é recusada por inteiro e a inscrição e o comprovante anteriores continuam valendo. O que uma regra fixa depois do envio, como o nome social ([`UNI-REQ-0153`](../requisitos/index.mdx)), continua fixo. Cada correção emite um novo comprovante, os anteriores são preservados e vale o último. Encerrado o prazo, não é possível enviar a correção pendente, que permanece guardada enquanto não houver novo envio aceito, descarte pelo candidato, encerramento ou cancelamento do processo seletivo (planejado, api#3264 e api#3292).
7. **A inscrição segue as regras do edital vigentes quando foi enviada pela primeira vez** ([`UNI-REQ-0084`](../requisitos/index.mdx)). Uma retificação posterior que mude o número de opções de curso não altera inscrições já enviadas. O rascunho, que ainda não foi enviado, acompanha a retificação (seção 6.2).
8. **Correção das opções de curso após o envio (decisão do PO em 22/10/2026).** A alteração da primeira ou da segunda opção de curso durante a correção de uma inscrição enviada fica pendente até a conclusão de um novo envio válido ([`UNI-REQ-0165`](../requisitos/index.mdx)). Enquanto a correção não for enviada, permanecem válidas as opções e as modalidades registradas no último comprovante. O novo envio passa pelas mesmas validações da inscrição, considerando as opções escolhidas, as modalidades correspondentes e os documentos exigidos. Se a correção for descartada ou não for enviada até o fim do prazo do formulário, a inscrição e o comprovante anteriores permanecem válidos, sem incorporar as alterações (planejado, api#3264).

**O que estas regras ainda não cobrem.** Elas tratam da escolha das opções na inscrição e do que fica registrado. O uso dessa escolha acontece depois, na classificação, e será definido em etapas futuras:

- **Aproveitamento das vagas pela segunda opção** ([`UNI-REQ-0045`](../requisitos/index.mdx)). A classificação preenche primeiro as vagas de cada curso com quem o escolheu como primeira opção. Se sobrarem vagas, elas são oferecidas, pela ordem de classificação, a quem escolheu aquele curso como segunda opção. Exemplo: Direito tem 30 vagas e só 25 candidatos aprovados em primeira opção; as 5 vagas restantes vão para os mais bem classificados que indicaram Direito como segunda opção.
- **Lista de espera** ([`UNI-REQ-0047`](../requisitos/index.mdx)). É a fila de quem não entrou nas vagas iniciais e aguarda ser chamado se alguém desistir ou não fizer a matrícula. O edital define se há lista de espera; quando há, o candidato escolhe na inscrição o curso em que quer ficar nela, e a escolha é obrigatória para enviar.

Até essas etapas existirem, a segunda opção fica registrada na inscrição e no comprovante, mas ainda não muda o resultado da classificação.

**Exemplo 1 — a escolha.** Um processo oferece Medicina, Direito, Engenharia da Computação e Engenharia Elétrica e permite duas opções. Marlene escolhe Direito como primeira opção e Engenharia da Computação como segunda. Ela responde ao formulário e envia os documentos uma só vez; o formulário e a lista de documentos já levam em conta os dois cursos. Se preferisse, Marlene poderia ter escolhido apenas Direito.

**Exemplo 2 — a modalidade muda de um curso para o outro.** Leandro declara ter deficiência, cursou o ensino médio em escola particular e, por isso, não concorre pelas cotas da lei: concorre em ampla concorrência e na ação afirmativa para pessoa com deficiência, que é institucional. Escolhe Direito como primeira opção e Engenharia Elétrica como segunda. Os dois cursos oferecem as cotas da lei, mas só Direito oferece a ação afirmativa para pessoa com deficiência. O comprovante mostra:

| Opção | Curso | Modalidades em que Leandro concorre |
|---|---|---|
| 1ª | Direito | Ampla concorrência; ação afirmativa para pessoa com deficiência |
| 2ª | Engenharia Elétrica | Ampla concorrência |

A elegibilidade de Leandro é a mesma nos dois cursos; o que muda é o que cada curso oferece.

**O que é recusado.** Helena tenta escolher Direito como primeira e como segunda opção: a segunda opção é recusada, pois tem de ser outro curso. Erick tenta indicar uma segunda opção em um processo que permite uma só: a segunda opção é recusada, pois nesse processo ela não existe.

---

### 6.2 Rascunho, descarte, cancelamento e retificação

Regras definidas na reunião de alinhamento de 20/10/2026 (CEPS, PO e líder técnico); requisitos [`UNI-REQ-0023`](../requisitos/index.mdx), [`UNI-REQ-0033`](../requisitos/index.mdx), [`UNI-REQ-0084`](../requisitos/index.mdx), [`UNI-REQ-0165`](../requisitos/index.mdx) e [`UNI-REQ-0167`](../requisitos/index.mdx); a decisão do líder técnico de 21/10/2026 sobre avanço e envio ([`UNI-REQ-0028`](../requisitos/index.mdx)) está ao fim da seção.

1. **O rascunho segue a versão do formulário da versão atual do processo.** Ao continuar depois de uma retificação, o candidato vê o formulário novo: as respostas a perguntas que saíram deixam de valer, as perguntas novas obrigatórias ficam pendentes, e a oferta ou a 2ª opção que a versão nova não admite são retiradas. A versão do formulário fica fixa a partir do primeiro envio.
2. **O candidato pode descartar o rascunho.** Ele some de "Minhas inscrições" e o candidato pode iniciar outro. Rascunho não se cancela.
3. **O candidato cancela só a inscrição enviada e só com as inscrições abertas.** Antes de confirmar, o sistema avisa que, para voltar a participar, o candidato terá de fazer uma inscrição nova, do zero, com o formulário da versão atual do processo. O número da inscrição cancelada não é reaproveitado e não há limite de cancelamentos. O motivo é opcional para o candidato: sem ele, fica registrado "a pedido do candidato". Quem cancelou e a data são sempre registrados.
4. **Ações do candidato em cada situação**, conforme a tabela abaixo.
5. **Retificação que altera o formulário.** O sistema não avisa os inscritos: a unidade responsável pelo processo seletivo os orienta por comunicado e e-mail. Quem não cancelar e refizer fica com a inscrição como a enviou. Quem está com a inscrição em rascunho é avisado, ao validá-la, de que houve mudança no formulário ou nas regras (proposta do líder técnico em 02/11/2026, [`UNI-REQ-0212`](../requisitos/index.mdx)). Como requisito futuro da administração, fica registrado o relatório de inscritos por data de envio e versão do formulário.

| Situação | Ações |
|---|---|
| Rascunho | Continuar e descartar. |
| Enviada, sem correção pendente, durante o período de inscrição | Corrigir os dados dentro do prazo do formulário (planejado, api#3264), cancelar e ver o comprovante. |
| Enviada, com correção pendente, durante o período de inscrição | Continuar a correção dentro do prazo do formulário (planejado, api#3264), descartar a correção, cancelar e ver o comprovante. |
| Enviada, sem correção pendente, após o período de inscrição e dentro do prazo do formulário | Corrigir os dados (planejado, api#3264) e ver o comprovante. |
| Enviada, com correção pendente, após o período de inscrição e dentro do prazo do formulário | Continuar a correção (planejado, api#3264), descartar a correção e ver o comprovante. |
| Enviada, com prazo do formulário encerrado e correção pendente, antes do encerramento ou cancelamento do processo seletivo | Descartar a correção e ver o comprovante (planejado, api#3264 e api#3292). |
| Enviada, com prazo do formulário encerrado e sem correção pendente | Ver o comprovante. |

**Correção pendente de inscrição enviada (decisões do PO em 22/10/2026).** A correção de uma inscrição já enviada é mantida separadamente da última versão enviada. Alterações em respostas e arquivos somente passam a valer após a conclusão de um novo envio válido, que gera outro comprovante. Até esse momento, a inscrição anteriormente enviada e seu comprovante permanecem inalterados. A homologação e a análise documental consideram exclusivamente as informações e os documentos do último envio válido ([`UNI-REQ-0165`](../requisitos/index.mdx) e [`UNI-REQ-0029`](../requisitos/index.mdx)).

**Avisos ao candidato.** Enquanto houver correção pendente, o formulário apresenta aviso visível de que as alterações ainda não são válidas e distingue os arquivos que já integram a inscrição enviada daqueles que dependem de novo envio. Ao tentar sair da página com alterações não enviadas, o sistema solicita confirmação. Em "Minhas inscrições", a existência da pendência é indicada como "Correção não enviada", sem modificar a situação válida da inscrição.

**Descarte da correção pendente.** A correção pendente é apagada de vez, sem histórico, somente quando seu conteúdo passa a integrar um novo envio aceito, quando o próprio candidato a descarta até o encerramento ou cancelamento do processo seletivo, ou no encerramento ou cancelamento do processo seletivo. Nos descartes, seus documentos também são apagados e seus arquivos exclusivos são agendados para limpeza do armazenamento, conforme o [`UNI-REQ-0169`](../requisitos/index.mdx). Arquivos já apresentados permanecem guardados conforme o [`UNI-REQ-0131`](../requisitos/index.mdx). O descarte não cancela a inscrição: a última versão enviada e seu comprovante permanecem válidos. A regra de descarte automático no fim do prazo confirmada pelo PO em 22/10/2026 foi substituída pela decisão do líder técnico em 01/12/2026 (uniplus-api#3264 e uniplus-api#3292). (planejado, api#3264 e api#3292)

**Notificação de correção pendente.** Além da indicação no portal, o sistema envia um e-mail ao candidato com dois dias de antecedência do fim do prazo do formulário, caso exista uma correção não enviada (planejado, api#3264). Após o prazo do formulário, a consulta mostra as respostas enviadas, que são as que valem, e avisa que a correção não foi enviada a tempo (planejado, api#3264; planejado, web#1913). A correção e seus arquivos continuam guardados sem efeito; se uma retificação reabrir o prazo, o candidato pode retomá-la e enviá-la (planejado, api#3264). Essa notificação é específica da correção pendente e não altera o tratamento das comunicações sobre retificações do edital descrito no item 5 desta seção.

**Avanço e envio no formulário** (decisão do líder técnico em 21/10/2026, a confirmar pelo PO). O candidato só avança de um passo para o seguinte quando o passo atual não tem pendência obrigatória (pergunta sem resposta, resposta inválida, termo obrigatório não marcado ou documento obrigatório não atendido); voltar a um passo anterior é sempre livre. "Enviar inscrição" só envia quando todos os passos estão válidos — perguntas, aceites e documentos obrigatórios — e, enquanto isso não ocorre, informa o motivo. O rodapé não apresenta contagem nem lista das pendências do formulário; respostas recusadas pelo servidor aparecem no rodapé em uma lista com a quantidade de recusas. Quando falta escolher o curso, inclusive se houver pendências, o botão leva à escolha sem enviar a inscrição. Depois da escolha do curso, ao acionar o botão com pendência ou documento obrigatório em verificação, a tela leva ao formulário correspondente e ao primeiro campo a corrigir, com o cursor nele, avançando de seção se necessário; somente quando não houver campo a corrigir, leva ao aviso de espera na seção do documento em verificação. Enquanto houver documento obrigatório em verificação, inclusive quando a tela leva primeiro ao campo a corrigir, aparece junto do botão, desde o primeiro clique, o aviso "Aguarde a verificação completa dos documentos obrigatórios para enviar a inscrição.". O envio permanece bloqueado até o fim da verificação. A orientação atende também a quem usa teclado e leitor de tela ([`UNI-REQ-0640`](../requisitos/index.mdx)). Se a tela estiver bloqueada por gravação, releitura ou necessidade de recarregar a página, o botão fica indisponível. O rascunho pode ser salvo com pendências. Durante a gravação, o botão acionado identifica se está salvando ou salvando e saindo, o outro fica indisponível e o estado é anunciado uma vez ao leitor de tela. A regra vale também na correção da inscrição enviada. O formulário válido controla o avanço e o envio, e o servidor continua conferindo tudo no envio ([`UNI-REQ-0023`](../requisitos/index.mdx) e [`UNI-REQ-0028`](../requisitos/index.mdx)).

**Prazo para corrigir e comprovante.** O botão de corrigir, o envio da correção e o prazo impresso no comprovante que vale seguem o prazo do formulário (planejado, api#3264). Pelo [`UNI-REQ-0144`](../requisitos/index.mdx) e pela decisão do líder técnico de 30/11/2026, os formulários obrigatórios da inscrição seguem o período da inscrição e são enviados juntos, em um único envio; a publicação e a retificação recusam prazo próprio que não cubra a inscrição. Há um comprovante por envio e um prazo de correção, o prazo do formulário, que cobre a inscrição. Formulários de outras fases, como isenção e habilitação, podem ter prazo próprio diferente e ficam fora do comprovante da inscrição ([`UNI-REQ-0216`](../requisitos/index.mdx)). Decisão do líder técnico em 02/12/2026 (uniplus-developers#772, uniplus-api#3264, PR uniplus-api#3350 e uniplus-web#1913).

### 6.3 Envio de documentos e atendimento especializado

Regras definidas pelo líder técnico em 20/10/2026, **a confirmar pelo PO**; requisitos [`UNI-REQ-0026`](../requisitos/index.mdx), [`UNI-REQ-0027`](../requisitos/index.mdx), [`UNI-REQ-0028`](../requisitos/index.mdx), [`UNI-REQ-0029`](../requisitos/index.mdx), [`UNI-REQ-0030`](../requisitos/index.mdx), [`UNI-REQ-0130`](../requisitos/index.mdx), [`UNI-REQ-0168`](../requisitos/index.mdx), [`UNI-REQ-0169`](../requisitos/index.mdx), [`UNI-REQ-0170`](../requisitos/index.mdx) e [`UNI-REQ-0173`](../requisitos/index.mdx). Cada item abaixo é uma decisão do líder técnico em 20/10/2026, a confirmar pelo PO, salvo onde o item indica outra data: o teto de 20 MB foi confirmado pelo PO em 23/10/2026, e o tratamento do arquivo em verificação é proposta do líder técnico confirmada pelo PO em 23/10/2026.

1. **O envio é feito no próprio formulário.** A pessoa candidata anexa no passo "Documentos" o que ainda não enviou, durante o período de inscrição para o rascunho antes do primeiro envio ou dentro do prazo do formulário para a correção da inscrição já enviada (planejado, api#3264). O documento já enviado, inclusive em outro formulário, atende à exigência de apresentação; novo envio do documento conhecido só é obrigatório quando quem analisa o marca para reenvio. Atualizar é opcional apenas enquanto o documento ainda não foi avaliado; depois de deferido, só se reenvia por pedido de quem analisa. Se a fase ou etapa admite recurso, quem recorre da análise documental anexa de novo cada documento indeferido, mesmo que seja o mesmo arquivo, junto com o pedido e os argumentos. O documento complementar é opcional, e o documento deferido não aceita novo envio. Sem documento indeferido, o recurso só com argumentos é aceito (UNI-REQ-0133 e UNI-REQ-0353). A análise de cada finalidade continua independente (UNI-REQ-0665). A página "Documentos" do portal, para acompanhar pendências depois do envio, fica para depois, ainda não implementada; a situação aparece na consulta da inscrição e no comprovante.
2. **O arquivo só vale depois de verificado.** O sistema aceita só PDF, JPEG e PNG, dentro dos formatos que a exigência permite, com o tamanho máximo da exigência ou, se ela não define, 10 MB; nenhum arquivo passa de 20 MB (teto confirmado pelo PO em 23/10/2026). O sistema confere também que o conteúdo corresponde ao formato (o PDF tem de começar como PDF). Até o resultado, o arquivo aparece como "em verificação" e ainda não atende a exigência. Arquivo com vírus é recusado e não é guardado. Toda recusa diz ao candidato o motivo (formato, tamanho, conteúdo que não corresponde ao formato, PDF protegido por senha ou verificação de segurança), sem nomear a ameaça encontrada. Se a verificação estiver fora do ar, o arquivo não é recusado: fica em verificação até ela voltar. Se o arquivo não chegou ou foi trocado depois de anexado, o candidato é avisado para enviá-lo de novo (proposta do líder técnico confirmada pelo PO em 23/10/2026). A verificação de segurança ([`UNI-REQ-0173`](../requisitos/index.mdx)) não recusa recurso legítimo do formato, como formulário preenchível ou PDF protegido só contra edição ou impressão; recusa o conteúdo que não consegue varrer por inteiro, como um arquivo com senha escondido dentro de um PDF; e a falha na atualização da base de ameaças não bloqueia o envio. O PDF que exige senha para abrir é recusado com a mensagem "Este PDF está protegido por senha. Envie o arquivo sem senha.".
3. **Proteção do arquivo.** Cada arquivo é guardado cifrado, protegido separadamente, conforme o parecer dos Encarregados de dados de 13/10/2026. O nome original não é guardado (a tela mostra "Arquivo 1 — PDF, 2 MB") e o local de guarda não contém dado pessoal.
4. **Conferência no envio da inscrição.** Falta de documento **obrigatório** recusa o envio, junto das demais recusas. Documento obrigatório ainda **em verificação** também não atende: o envio espera o resultado, e o prazo vale para o envio da inscrição. Se as inscrições se encerram com documento obrigatório em verificação, a inscrição não é enviada; se a verificação ficar fora do ar perto do encerramento, cabe à comissão prorrogar o prazo por retificação do edital (proposta do líder técnico confirmada pelo PO em 23/10/2026). Quando a exigência aceita alternativas ("laudo **ou** atestado"), o documento alternativo atende. Documento **não obrigatório** que falta não impede o envio; o comprovante registra a consequência. A correção da inscrição enviada passa pela mesma conferência.
5. **Nada se apaga por mudança de resposta ou de edital.** Se o candidato muda uma resposta, ou o edital é retificado e a exigência some, o arquivo deixa de contar e pode voltar a contar se a exigência voltar. Se a pessoa não o retirar, ele permanece guardado, inclusive após o envio e o fim do prazo do formulário, e não integra o comprovante enquanto a exigência não se aplica. No fim do prazo, nada é apagado ou retirado: a rotina só marca como apresentados os arquivos cujo documento consta do último comprovante (planejado, api#3264). Se não tiver sido apresentado, ele é apagado no encerramento ou cancelamento do processo seletivo, junto com as correções pendentes (planejado, api#3292). O arquivo já apresentado não é apagado nesse momento e segue a guarda legal ([`UNI-REQ-0131`](../requisitos/index.mdx)). Decisão do líder técnico em 01/12/2026 (uniplus-api#3264 e uniplus-api#3292).
6. **Descarte do rascunho e remoção de arquivo.** Descartar o rascunho apaga de vez a inscrição e seu conteúdo, sem histórico; seus arquivos são agendados para limpeza do armazenamento. O projeto não guarda dados do rascunho descartado, que deixa de existir e não conta como ativo. O arquivo removido do rascunho também é apagado de vez, sem histórico, e agendado para limpeza. Não há marcação como excluído nem prazo de 90 dias para esses casos. Cancelar a inscrição enviada não exclui os arquivos já apresentados, que seguem a retenção da tabela de temporalidade (`UNI-REQ-0131`). Decisão do líder técnico em 29/11/2026 (uniplus-api#3264).
7. **Retirada e substituição de arquivos durante a correção (decisão do PO em 22/10/2026).** O candidato pode retirar ou substituir arquivos que constaram de envios anteriores enquanto corrige a inscrição ([`UNI-REQ-0165`](../requisitos/index.mdx)). A retirada ou substituição só produz efeitos após um novo envio válido. O arquivo retirado deixa de integrar a versão vigente da inscrição e não consta do novo comprovante. Os comprovantes anteriores e os registros documentais correspondentes permanecem inalterados, observadas as regras de retenção do [`UNI-REQ-0131`](../requisitos/index.mdx). Se a retirada deixar uma exigência documental obrigatória sem atendimento, o novo envio é recusado ([`UNI-REQ-0028`](../requisitos/index.mdx)).
8. **Arquivos exclusivos de correções descartadas (decisão do líder técnico em 01/12/2026 (uniplus-api#3264 e uniplus-api#3292)).** Quando o candidato descarta a correção pendente até o encerramento ou cancelamento do processo seletivo, ou o processo seletivo se encerra ou é cancelado, ela e seus documentos são apagados de vez, sem histórico (planejado, api#3264 e api#3292). Os arquivos exclusivos da correção são agendados para limpeza do armazenamento antes de serem apagados, conforme o [`UNI-REQ-0169`](../requisitos/index.mdx). Os arquivos já apresentados permanecem sujeitos à retenção documental aplicável.
9. **Preservação documental.** Os arquivos já apresentados seguem as obrigações de retenção documental ([`UNI-REQ-0131`](../requisitos/index.mdx)); o descarte do rascunho e a remoção de arquivo do rascunho seguem o item 6 ([`UNI-REQ-0169`](../requisitos/index.mdx)).
10. **Comprovante.** Para cada documento exigido, traz se é obrigatório, se foi enviado, não foi enviado ou está pendente e, enquanto ele não consta como enviado, a consequência por escrito. O comprovante nunca diz que o documento foi atendido: quem decide é a banca ([`UNI-REQ-0171`](../requisitos/index.mdx)). Para cada arquivo, traz o código de verificação (SHA-256), o tamanho e o formato — nunca o nome original nem onde está guardado. O comprovante nunca traz arquivo em verificação: documento não obrigatório ainda em verificação no envio consta como pendente, salvo a alternativa de um grupo "um ou outro" já atendido, que consta como dispensada.
11. **Quem acessa.** Só o próprio candidato é titular dos seus arquivos. Ele visualiza e baixa o arquivo que enviou, depois de verificado, para ter certeza de que mandou o arquivo correto (definição repassada pelo líder técnico em 23/10/2026). O CEPS ainda não os consulta pelo sistema (risco registrado): o acesso por operação administrativa auditada, com registro do acesso sem o conteúdo, entra antes da análise do atendimento (uniplus-api#2040), e o da banca fica para a homologação.
12. **Documentos do atendimento especializado são obrigatórios para quem solicita atendimento.** Sem o documento de cada condição declarada, a inscrição não é enviada: o documento é o que dá direito ao atendimento e permite ao CEPS organizá-lo. Quem não solicita atendimento não recebe a exigência. A análise do documento se dará na homologação documental (`UNI-REQ-0041`). Definição do PO em 22/10/2026.
13. **O modelo de formulário traz os documentos padrão.** Ao aplicar o modelo a um processo, o conjunto abaixo é copiado para a configuração do processo, na fase de inscrição; o administrador pode ajustá-lo, e o ajuste vale só para aquele processo. Há uma exigência por condição, só para quem solicita atendimento; quem declara duas condições comprova as duas; condição que o processo não oferta, ou que não tem documento na tabela (pessoa idosa), não gera exigência; reaplicar o modelo substitui os documentos de inscrição do processo, inclusive os ajustados; aplicar o modelo exige a fase de inscrição no cronograma. A tabela e a base legal abaixo foram definidas pelo PO em 22/10/2026; o processo só é publicado com a base legal resolvida.

| Condição de atendimento | Documento exigido |
|---|---|
| Toda condição do catálogo, exceto lactante e pessoa idosa, inclusive outra condição específica | Laudo médico |
| Lactante | Certidão de nascimento da criança (não depende do sexo declarado); permite ao CEPS preparar a sala em que o acompanhante fica com o bebê |
| Pessoa idosa | Nenhum (a idade vem do cadastro) |

O documento comprova a condição, não o recurso solicitado.

**Base legal.** Indicada pelo PO. Para lactante, a Lei nº 13.872/2019, art. 2º, § 2º, que prevê a prova da idade da criança pela certidão de nascimento. Para as demais condições, a Lei nº 13.146/2015 (Lei Brasileira de Inclusão), o Decreto nº 9.508/2018, na redação do Decreto nº 9.546/2018, que prevê a comprovação da deficiência na inscrição, e o Decreto nº 3.298/1999. A Lei nº 13.872/2019 e os decretos tratam de concurso público: o processo seletivo os adota como referência, e exigir o documento já na inscrição é regra do edital.

**Exemplo 1 — pessoa com deficiência.** Leandro declara pessoa com deficiência e solicita atendimento. O passo "Documentos" pede o laudo médico. Ele anexa um PDF de 2 MB, que passa pela verificação, e envia a inscrição. O comprovante traz o laudo como enviado, com o código de verificação, o tamanho e o formato, sem o nome do arquivo.

**Exemplo 2 — sem o documento.** Camila declara a condição lactante, solicita atendimento e não anexa a certidão de nascimento da criança. O envio da inscrição é recusado, informando que falta a certidão. Ela anexa a certidão e envia; ou, se desistir do atendimento, retira a solicitação e envia sem a exigência.

**Exemplo 3 — mudança de resposta no rascunho.** Helena anexa o laudo, desmarca por engano a condição e marca de novo: o laudo continua anexado. Se enviasse a inscrição sem a condição marcada, o laudo permaneceria guardado depois do fim do prazo, sem integrar o comprovante, e seria apagado no encerramento ou cancelamento do processo seletivo, junto com as correções pendentes (planejado, api#3292; decisão do líder técnico em 01/12/2026).

**Exemplo 4 — documento alternativo.** A exigência aceita "laudo médico ou atestado de profissional habilitado". Lúcia anexa só o atestado: a exigência está atendida e o envio não é recusado.

**Exemplo 5 — descarte e cancelamento.** Valentina descarta o rascunho: a inscrição e seu conteúdo são apagados de vez, sem histórico, os arquivos são agendados para limpeza do armazenamento e ela pode começar outra inscrição no mesmo processo. Marlene cancela a inscrição enviada e os arquivos já apresentados continuam guardados pelo prazo de retenção.

**Exemplo 6 — correção descartada.** Helena enviou a inscrição com um laudo médico em PDF, registrado no comprovante. Depois, iniciou uma correção, retirou o laudo anterior da versão em preparação e anexou outro arquivo. Antes de concluir o novo envio, decidiu descartar a correção. A correção e seus documentos são apagados de vez, sem histórico, e o arquivo exclusivo é agendado para limpeza do armazenamento antes de ser apagado, conforme o [`UNI-REQ-0169`](../requisitos/index.mdx). A inscrição anteriormente enviada permanece válida, com o laudo original e o comprovante inalterados. Se Helena não a tivesse descartado, a correção pendente permaneceria guardada após o prazo e poderia ser retomada se uma retificação reabrisse o prazo. Ela seria apagada no encerramento ou cancelamento do processo seletivo, caso não houvesse novo envio aceito ou descarte pela candidata antes disso (planejado, api#3264 e api#3292).

## 7. Cotas e modalidades de concorrência

Esta é a área mais sensível do sistema, por implementar a Lei de Cotas (Lei 12.711/2012, atualizada pela Lei 14.723/2023) e as ações afirmativas institucionais da Unifesspa (Resolução 967/2026). O princípio geral: o candidato nunca escolhe diretamente uma cota como `LB_PPI`. Ele responde a um conjunto de perguntas simples (autodeclarações e opções de concorrer), e o sistema calcula automaticamente todas as modalidades a que ele passa a concorrer.

### 7.1 As modalidades de concorrência

| Código | Natureza | Quem concorre |
|---|---|---|
| AC | Ampla concorrência | Todos os candidatos dos processos que oferecem ampla concorrência, independentemente de cota. |
| `AC_PCD` | Ação afirmativa | Pessoa com deficiência que deseja concorrer como tal, tenha ou não optado pelas cotas da lei, independentemente de renda; quem optou concorre primeiro às vagas de pessoa com deficiência da lei (`UNI-REQ-0266`). Nos PSR, são reservadas duas vagas em cada curso (Resolução 967/2026, art. 1º); o edital as retira da ampla concorrência. O edital a apresenta com o rótulo V; V é apenas um rótulo de exibição, não um código próprio. |
| `LI_EP` | Cota | Escola pública, independentemente de renda. |
| `LI_PPI` | Cota | Escola pública, mais preto, pardo ou indígena, independentemente de renda. |
| `LI_Q` | Cota | Escola pública, mais quilombola, independentemente de renda. |
| `LI_PCD` | Cota | Escola pública, mais pessoa com deficiência, independentemente de renda. |
| `LB_EP` | Cota | Escola pública com o critério de renda familiar per capita aplicável ao processo. |
| `LB_PPI` | Cota | Escola pública, mais preto, pardo ou indígena, com o critério de renda aplicável ao processo. |
| `LB_Q` | Cota | Escola pública, mais quilombola, com o critério de renda aplicável ao processo. |
| `LB_PCD` | Cota | Escola pública, mais pessoa com deficiência, com o critério de renda aplicável ao processo. |

O domínio da modalidade derivada também inclui `AC_I` e `AC_Q` ([UNI-REQ-0076](../requisitos/index.mdx)). A natureza de cada modalidade está em [UNI-REQ-0141](../requisitos/index.mdx). Além dessas dez, `AC_I` e `AC_Q` são ofertadas somente no processo seletivo próprio para indígenas e quilombolas, que não oferece ampla concorrência nem outra modalidade, com acréscimo de duas vagas para indígenas e duas para quilombolas em cada curso (Resolução 967/2026, art. 2º; [UNI-REQ-0096](../requisitos/index.mdx)). Quem concorreu às vagas de um grupo pode ocupar as do outro quando não houver mais aprovados aguardando chamada na lista de espera do grupo que recebeu a reserva. Em processo que não oferta as cotas da lei, como o PSE Educação do Campo, a reserva de pessoa com deficiência também usa `AC_PCD`, pela regra de distribuição `DISTRIBUICAO_COM_AMPLA_CONCORRENCIA_E_PESSOA_COM_DEFICIENCIA` ([UNI-REQ-0140](../requisitos/index.mdx)).

As modalidades com renda (grupo LB) também concorrem à modalidade equivalente independente de renda (grupo LI). Em outras palavras: quem tem direito à cota de renda concorre tanto na sua cota específica de baixa renda quanto na versão sem exigência de renda. O critério é renda per capita igual ou inferior a um salário mínimo, incluindo quem tem renda exatamente igual a esse valor (`UNI-REQ-0076`, Lei 12.711/2012, art. 1º, parágrafo único, e Resolução 967).

### 7.2 Concorrência dupla (Lei 14.723/2023)

> Concorrência simultânea. Nos processos que oferecem ampla concorrência, todo candidato concorre nela e, para cada modalidade reservada, somente quando é elegível e opta por concorrer a ela, sendo classificado na situação mais favorável. Nesses processos, a ampla concorrência (AC) sempre entra no conjunto de modalidades. O Processo Seletivo para Indígena e Quilombola oferece apenas `AC_I` e `AC_Q`, sem ampla concorrência nem cota da lei; nele, o candidato concorre só às vagas por acréscimo. Cota da lei e ação afirmativa, porém, só se somam na reserva de pessoa com deficiência: quem opta pelas cotas da lei e concorre como pessoa com deficiência concorre às vagas de pessoa com deficiência da lei e também a `AC_PCD`, ocupando uma única vaga ([UNI-REQ-0142](../requisitos/index.mdx), [UNI-REQ-0266](../requisitos/index.mdx)). A derivação pode produzir várias reservas; quando implementada, a inscrição terá no máximo um papel de ampla e um papel reservado, sem limitar esse conjunto. A relação entre o papel reservado e o conjunto derivado será definida pela decisão proposta ao PO, com validação jurídica.

### 7.3 O formulário de cotas (as perguntas)

A definição das cotas segue o formulário da Unifesspa, com a origem escolar em duas perguntas definida pelo `UNI-REQ-0148`. Para cada dimensão de cota, há uma elegibilidade e uma opção de concorrer (você deseja concorrer a essa cota?). A elegibilidade é uma autodeclaração (você é / você se enquadra?), exceto a de escola pública, que não é perguntada: é calculada de onde e como o candidato cursou o ensino médio (`UNI-REQ-0148`). Ser elegível não basta: a cota só entra se o candidato escolher concorrer a ela.

| Dimensão | Autodeclaração | Opção de concorrer |
|---|---|---|
| Deficiência | Você se autodeclara pessoa com deficiência? | Deseja concorrer às vagas reservadas a pessoas com deficiência? |
| Escola pública | Não é perguntada: é calculada de onde e como o candidato cursou o ensino médio (`UNI-REQ-0148`). | Deseja concorrer às vagas reservadas a egressos de escola pública? |
| Cor/raça | Como se autodeclara: amarela, branca, indígena, preta ou parda? | Deseja concorrer às vagas reservadas a pretos, pardos e indígenas? |
| Quilombola | Você se autodeclara pessoa quilombola? | Deseja concorrer às vagas reservadas a quilombolas? |
| Renda | Sua família atende ao critério de renda per capita aplicável ao processo? | Deseja concorrer às vagas reservadas por critério de renda? |

Em processo publicado a partir de agora, quem se autodeclara pessoa com deficiência responde também "Quais são os seus tipos de deficiência?", com a ajuda "Marque todos os que se aplicam a você. Quem tem deficiência múltipla marca cada uma delas." Marcar ao menos um tipo é obrigatório, e basta um só laudo que cubra todos os tipos marcados, não um por tipo (decisão do líder técnico em 05/12/2026, `UNI-REQ-0012`). O tipo de deficiência é dado sensível, tratado por cumprimento de obrigação legal para o enquadramento na reserva de vagas, e só quem tem a permissão de consultar dado sensível lê os tipos marcados (`UNI-REQ-0208`).

A opção de concorrer às vagas de escola pública é a **opção pelas cotas da lei**: todas as oito cotas dependem dela, inclusive `LI_PCD` e `LB_PCD`. O candidato não escolhe modalidade — responde às perguntas, e o sistema o enquadra em todas as modalidades que as respostas permitem.

### 7.4 Regras de exibição das perguntas

As perguntas não aparecem todas de uma vez: a exibição de cada uma depende das condições definidas com os dados citáveis no enunciado do `UNI-REQ-0145`. Essas regras vêm do próprio formulário oficial:

- A opção de concorrer a uma cota só aparece para quem é elegível a ela — pela autodeclaração ou, no caso da escola pública, pelo cálculo a partir da origem escolar.
- Se as respostas de origem escolar mostram que o candidato não é egresso de escola pública, ou ele é egresso mas não deseja concorrer às vagas de escola pública, as perguntas de opt-in de cor/raça, quilombola e renda não aparecem (a autodeclaração de cor/raça do conjunto básico continua) — ele não optou pelas cotas da lei e segue para a ampla concorrência. A dimensão de deficiência é exceção: a pessoa com deficiência que deseja concorrer como tal concorre também à ação afirmativa `AC_PCD` (rotulada V), qualquer que seja a escola em que estudou.
- Se o candidato se declara amarela ou branca, a pergunta de concorrer à cota de cor/raça não aparece.
- Se o candidato se declara indígena, a dimensão quilombola não aparece — a legislação não permite acumular as duas.
- A condição de indígena é dado próprio de elegibilidade (`UNI-REQ-0147`): na habilitação exige a declaração de pertencimento e não passa por heteroidentificação, apenas por análise de documentos.

### 7.5 Como o sistema calcula as modalidades a partir das respostas

Nos processos que oferecem as cotas da lei, a partir das autodeclarações e das opções de concorrer, o sistema aplica a composição da Lei de Cotas e produz o conjunto de modalidades a que o candidato concorre. Nas linhas abaixo, dizer que o candidato concorre por X significa que ele fez as duas coisas: é elegível a X — por autodeclaração ou, na escola pública, pelo cálculo da origem escolar — e optou por concorrer à cota X. Apenas ser elegível não coloca ninguém na cota.

A tabela abaixo é uma **amostra ilustrativa** dos casos mais representativos, para dar intuição do cálculo — não é a fonte normativa. Para essas dez modalidades, o critério de aceite obrigatório é a regra de derivação congelada: as regras R0–R9 (a ampla concorrência, a ação afirmativa `AC_PCD` e as oito cotas da Lei 12.711) e todas as combinações da matriz completa são normativas por [`UNI-REQ-0076`](../requisitos/index.mdx), e o resultado exato de qualquer combinação dessas dez (inclusive as omitidas desta amostra) é o que a regra congelada produz. "Opta pelas cotas da lei" significa ser egresso de escola pública e responder que deseja concorrer às vagas de escola pública (§7.3). No processo próprio para indígenas e quilombolas, o cálculo também pode derivar `AC_I` e `AC_Q`, conforme as declarações e opções do candidato; somente essas duas são ofertadas nesse processo ([UNI-REQ-0096](../requisitos/index.mdx)). A tabela mostra as modalidades em que cada candidato concorreria numa oferta com as dez modalidades. Em cada oferta, o candidato concorre apenas às modalidades que suas respostas permitem e que a oferta possui ([`UNI-REQ-0164`](../requisitos/index.mdx)).

| Perfil do candidato (opções ativas) | Concorre a |
|---|---|
| Não opta pelas cotas da lei e não concorre por deficiência | AC |
| Concorre por deficiência; não é de escola pública | AC, `AC_PCD` |
| Concorre por deficiência; é de escola pública, mas não opta pelas cotas da lei | AC, `AC_PCD` |
| Concorre por deficiência; opta pelas cotas da lei; não concorre por renda | AC, `LI_EP`, `LI_PCD`, `AC_PCD` |
| Concorre por deficiência; opta pelas cotas da lei; concorre por renda | AC, `LI_EP`, `LB_EP`, `LI_PCD`, `LB_PCD`, `AC_PCD` |
| Opta pelas cotas da lei; não concorre por renda | AC, `LI_EP` |
| Opta pelas cotas da lei; concorre por renda | AC, `LI_EP`, `LB_EP` |
| Preto/pardo/indígena, opta pelas cotas da lei, concorre por PPI; não concorre por renda | AC, `LI_EP`, `LI_PPI` |
| Preto/pardo/indígena, opta pelas cotas da lei, concorre por PPI; concorre por renda | AC, `LI_EP`, `LB_EP`, `LI_PPI`, `LB_PPI` |
| Preto/pardo/indígena elegível, opta pelas cotas da lei, mas não concorre por PPI; não concorre por renda | AC, `LI_EP` |
| Quilombola (não indígena), opta pelas cotas da lei, concorre por Q; não concorre por renda | AC, `LI_EP`, `LI_Q` |
| Quilombola (não indígena), opta pelas cotas da lei, concorre por Q; concorre por renda | AC, `LI_EP`, `LB_EP`, `LI_Q`, `LB_Q` |
| Preto/pardo, opta pelas cotas da lei, concorre por PPI e por Q; não concorre por renda | AC, `LI_EP`, `LI_PPI`, `LI_Q` |
| Preto/pardo, opta pelas cotas da lei, concorre por PPI e por Q; concorre por renda | AC, `LI_EP`, `LB_EP`, `LI_PPI`, `LB_PPI`, `LI_Q`, `LB_Q` |
| Várias dimensões: concorre por deficiência e por PPI; opta pelas cotas da lei; concorre por renda | AC, `LI_EP`, `LB_EP`, `LI_PCD`, `LB_PCD`, `LI_PPI`, `LB_PPI`, `AC_PCD` |

Pontos de atenção que o formulário resolve automaticamente:

- Autodeclarar não é concorrer. Quem se declara com deficiência mas responde que não deseja concorrer como tal não entra em `AC_PCD` nem em `LI_PCD`/`LB_PCD`.
- Renda amplia, não substitui. Quem concorre por renda (grupo LB) concorre também à versão sem renda (grupo LI). Quem não opta por concorrer por renda mantém apenas as modalidades independentes de renda.
- Cota da lei e ação afirmativa só se somam na reserva de pessoa com deficiência. A pessoa com deficiência que não opta pelas cotas da lei — por não ser egresso de escola pública ou por recusá-las — concorre a `AC_PCD` (a modalidade rotulada V no edital); a que opta concorre a `LI_PCD` (e `LB_PCD`, se concorre por renda) e também a `AC_PCD`, que é preenchida depois das vagas da lei, ocupando uma única vaga ([UNI-REQ-0142](../requisitos/index.mdx), [UNI-REQ-0266](../requisitos/index.mdx), [UNI-REQ-0268](../requisitos/index.mdx)).
- Indígena nunca gera cota quilombola (exclusão prevista em lei).
- Restrição pela oferta. O candidato concorre apenas às modalidades que o processo oferece, para as quais é elegível e, quando aplicável, pelas quais optou. Com cursos escolhidos, o conjunto assim obtido é ainda restringido, opção por opção, às modalidades que o curso daquela opção oferece (seção 6.1, `UNI-REQ-0164`); essa restrição por curso é outra, feita sobre a elegibilidade do candidato, e não substitui a garantia na origem descrita a seguir. A restrição à oferta do processo é garantida na origem: uma regra de derivação que contribua uma modalidade fora da oferta é recusada na configuração e barrada na publicação (fail-closed), não filtrada em silêncio — de modo que o candidato nunca concorre a uma modalidade não ofertada.

### 7.6 Remanejamento de vagas não preenchidas

Duas regras distintas atuam aqui:

- Precedência de opções de curso (`UNI-REQ-0045`). Vagas da 1ª opção de curso são processadas antes de qualquer realocação para a 2ª opção.
- Preenchimento das vagas entre modalidades (`UNI-REQ-0056`). A configuração declara, e a versão publicada congela, a **ordem de ocupação** das modalidades e o **quadro de remanejamento**: uma linha por modalidade ofertada, com os destinos da vaga que fica sem candidato, na ordem; o último destino da linha é o destino final, e a ampla concorrência não tem destino. Nos conjuntos fechados de modalidades, a ordem e o quadro repetem os da regra escolhida no catálogo; a ordem das cotas segue a Portaria Normativa MEC nº 18/2012, e a AC_PCD vem por último, depois das cotas da lei. Nos PSR, a vaga sem candidato é remanejada na hora, antes de passar à modalidade seguinte (decisão do CEPS de 21/12/2026). No conjunto aberto, cada linha segue o cadastro da modalidade. A ordem importa: mudá-la muda a modalidade para onde a vaga vai primeiro e, portanto, quem é convocado. O preenchimento substitui a antiga ordem de remanejamento, que só tinha as oito cotas da lei; os processos já publicados com ela adotam o preenchimento por retificação, preservando o remanejamento publicado.

O preenchimento das vagas já fica congelado na publicação; o cálculo que ocupa as vagas e remaneja pelo quadro permanece em etapa futura.

---

## 8. Coleta de dados a partir do formulário

Esta seção explica como o sistema entende e organiza as respostas do candidato — o mecanismo que sustenta tanto o cálculo de cotas quanto a exigência de documentos.

### 8.1 Dados informados e dados calculados

O sistema distingue três tipos de informação sobre o candidato:

- Dados informados pelo candidato — as respostas do formulário: autodeclarações (deficiência, cor/raça, quilombola, renda), onde e como cursou o ensino médio, e opções de concorrer. Essas respostas são escolhidas numa lista pré-definida; dados como nome, datas e endereço são digitados, com formato validado; nome, textos e endereço nunca entram em regra — do endereço, entram só a UF e o município, por derivação; data entra só por meio de derivado relativo à data de referência, como a faixa etária. Egresso de escola pública não é perguntado: é calculado a partir de onde e como o candidato cursou o ensino médio. Cada valor da lista traz uma descrição do seu significado, para orientar a escolha.
- Dados calculados pelo sistema (derivados) — informações que o sistema deduz automaticamente dos dados informados, por regra configurada ou por mecanismo do próprio sistema (`UNI-REQ-0075`). O exemplo central de regra configurada é a modalidade de concorrência: o candidato responde às perguntas de cota e o sistema calcula o conjunto de modalidades (seção 7.5). São calculados pelo próprio sistema, sem configuração do administrador, a faixa etária (da data de nascimento, usada para decidir exigências de documento), a UF e o município (do endereço) e o egresso de escola pública (da origem escolar, `UNI-REQ-0148`).
- Dados de integração — informações vindas de outra fonte ou sistema (por exemplo, atributos do candidato importados), com origem própria e resolvidas como os demais fatos. A natureza é suportada no modelo desde já; o que ainda não existe é uma fonte concreta de integração conectada. Não são respostas do formulário nem resultado de derivação; um dado como a nacionalidade só é usado como fato quando tem uma origem definida (informado ou de integração). Ver as três naturezas de fato na página [Coleta de fatos e derivação de modalidade](./coleta-fatos-derivacao.md).

> Por que essa distinção importa. Modelar a modalidade como dado calculado — e não como uma escolha direta do candidato — evita erros e fraudes, garante que a Lei de Cotas seja aplicada de forma uniforme e permite mudar as regras de composição por configuração, sem desenvolvimento. A regra de cálculo é parte da configuração e é congelada na publicação (`UNI-REQ-0019`).

### 8.2 Campos condicionais

Cada campo do formulário pode ter pré-condições: ele só é apresentado ao candidato quando essas condições são satisfeitas. Os dados citáveis são os do enunciado do `UNI-REQ-0145`. Isso é o que faz o formulário abrir a pergunta de concorrer só para quem é elegível à cota, ou ocultar o bloco quilombola para quem se declara indígena. As pré-condições são configuradas (não programadas) e ficam congeladas na publicação.

### 8.3 Não se aplica é diferente de pendente

Uma sutileza importante de negócio: nem toda pergunta em branco significa a mesma coisa. O sistema distingue quatro situações, e a diferença entre elas decide se algo é dispensado, fica pendente ou segue como não informado:

| Situação | Estado | Efeito de negócio |
|---|---|---|
| Pré-condição da pergunta é comprovadamente falsa (a pergunta não se aplica ao caso — por exemplo, a pergunta de renda para quem não é de escola pública) | Não se aplica | Resultado definitivo. Aquela cota, ou aquele caminho de exigência, é dispensado — o candidato não concorre por ali / não precisa daquele documento por aquele motivo. |
| A pergunta se aplica, apareceu e ainda não foi respondida — obrigatória, ou opcional com a etapa em aberto | Pendente | O item fica pendente, nunca dispensado silenciosamente. O sistema mantém a exigência sinalizada até haver resposta. |
| Ainda não se sabe se a pergunta se aplica, porque depende de outra resposta que falta | Pendente | Também fica pendente — não se conclui não se aplica enquanto houver dúvida. Só a pré-condição comprovadamente falsa dispensa. |
| A pergunta é opcional, apareceu e foi deixada em branco, com a etapa concluída | Não informado | Resolvido sem valor: não trava as regras seguintes, e nenhuma condição sobre ele é verdadeira. Só pode ser opcional o campo que não alimenta derivação nem é citado por negação; o campo que alimenta é obrigatório sempre que aparece (`UNI-REQ-0074`). |

Uma ressalva importante: um documento pode ser exigido por mais de um motivo. Quando um caminho deixa de exigir o documento, isso afeta apenas aquele caminho — o documento pode continuar exigido por outro. A exigência é dispensada quando **nenhum** caminho que poderia torná-la necessária está ativo — ou seja, cada caminho resultou em não se aplica **ou** em falso (as respostas simplesmente não satisfazem o gatilho, como um candidato que não concorre àquela cota). Basta **um** caminho indeterminado (dúvida ainda não resolvida) para manter a exigência pendente.

> Princípio da segurança (na dúvida, não dispensa). Sempre que faltar uma informação necessária para decidir se algo se aplica, o sistema mantém o item pendente — nunca o descarta em silêncio. Uma exigência só é dispensada quando há certeza de que ela realmente não se aplica. Isso evita que um documento deixe de ser cobrado por falta de dado.

### 8.4 Ordem de coleta

O sistema garante uma ordem lógica: um documento nunca é solicitado antes de existir a informação que o dispara. Se, na inscrição, um documento só é exigido de quem concorre à cota de renda, ele não aparece antes de o candidato responder à pergunta de renda. Da mesma forma, uma informação usada apenas em uma fase posterior (por exemplo, na habilitação) não pode disparar exigência de documento na fase de inscrição.

---

## 9. Documentos exigidos

O coração da configuração de documentos é declarar, para cada documento comprobatório: de quem é exigido, em que fase, se é obrigatório, qual a consequência de não apresentá-lo e qual a base legal. Tudo isso é congelado na publicação.

### 9.1 De quem o documento é exigido

Cada documento declara explicitamente sua aplicabilidade:

- Geral — exigido de todos os candidatos.
- Condicional — exigido apenas de quem satisfaz uma condição sobre os dados do candidato (por exemplo, apenas de quem concorre à cota PPI, ou apenas de homens brasileiros de 18 a 45 anos, para quitação militar).

As condições são montadas de forma controlada, combinando os dados do candidato com um conjunto fixo de operadores de comparação: é igual a / é diferente de (para um único valor), está em um conjunto / não está em um conjunto (para pertencer ou não a uma lista de valores) e maior ou igual / menor ou igual (para números). Uma faixa numérica — por exemplo, de 18 a 45 anos — é expressa combinando os dois limites (maior ou igual a 18 e menor ou igual a 45). O administrador monta a condição num construtor visual; ele nunca escreve código. Uma exigência condicional que determina resultado (com consequência que muda o resultado ou, sem consequência declarada, obrigatória) e não tem nenhuma condição — logo não se aplicaria a ninguém — é barrada na publicação.

### 9.2 Documentos alternativos e estruturas compostas

Às vezes um mesmo requisito pode ser comprovado por documentos diferentes (apresente A ou B). O sistema permite agrupar exigências alternativas: apresentar um dos documentos do grupo satisfaz o requisito inteiro.

Quando o processo seletivo precisar, é possível montar estruturas mais ricas do que um simples ou, todas por configuração:

- Combinações de e / ou / pelo menos N de aninhadas — por exemplo, apresente (A e B) ou C, ou pelo menos 2 dos documentos da lista.
- Quantidade de vias — uma exigência pode pedir mais de uma apresentação do mesmo documento (por exemplo, os comprovantes de residência dos últimos meses), distinguindo o que é um documento do que é um arquivo (frente e verso contam como uma apresentação). Cada via esperada tem identidade própria (por exemplo, um mês específico do calendário congelado): vias duplicadas de um mesmo mês não suprem um mês exigido que esteja faltando — o mês ausente permanece pendente.
- Repetição por pessoa — um conjunto de documentos pode ser exigido por membro do núcleo familiar, repetindo-se para cada pessoa informada.

A análise julga cada finalidade separadamente, com resultado e consequência próprios. Um único histórico escolar pode comprovar a conclusão do ensino médio sem comprovar que foi cursado integralmente em escola pública; a conclusão comprovada não é recusada pela outra finalidade. O histórico já enviado é reaproveitado, inclusive em outro formulário, e a banca marca a finalidade não atendida e o motivo, e o registro sem identificação ou motivo é recusado. Após a publicação, a pessoa vê ambos sem autoria nem votos (UNI-REQ-0653 e UNI-REQ-0657). Se houver recurso, anexa de novo o documento para a finalidade indeferida, mesmo que seja o mesmo arquivo, junto com o pedido e os argumentos. A finalidade deferida não aceita novo envio no recurso. A atualização opcional vale apenas antes da avaliação, e o reenvio do documento deferido só ocorre por pedido de quem analisa (UNI-REQ-0353 e UNI-REQ-0665). Planejado em uniplus-api#3715 (avaliação), uniplus-api#3716 (publicação), uniplus-api#3719 (formulário de recurso) e uniplus-api#3703 (configuração). Decisão do líder técnico de 12/12/2026; planejado em uniplus-api#3443 (escola pública) e uniplus-api#3696 (bancas), com detalhamento da escola pública em uniplus-api#3718.

Cada item de documento tem, a qualquer momento, uma situação clara (satisfeito, pendente, indeterminado, não se aplica ou impossível de cumprir), e o sistema acompanha essa situação ao longo da análise. O detalhamento formal dessas estruturas está na especificação e pode ser anexado, se necessário.

### 9.3 Consequência de não comprovar

O administrador pode declarar uma consequência para cada exigência documental ou grupo de alternativas, para a ausência em banca da fase ou da etapa e para a falta de envio de formulário (UNI-REQ-0501 e UNI-REQ-0502). A consequência da ausência que muda o resultado só pode ser declarada em banca que avalia o mérito e em que a pessoa candidata comparece, como heteroidentificação, prova de títulos ou entrevista. O papel vem do tipo de banca registrado no processo (UNI-REQ-0139 e UNI-REQ-0522). A publicação recusa a consequência que muda o resultado em banca cujo papel é julgar a 1ª instância, julgar a 2ª instância ou importar dados, como notas do INEP ou candidatos, pois a pessoa candidata não comparece a essas bancas. Essas bancas aceitam «Sem efeito no resultado». Sem declaração, a falta não tem consequência própria. Não há declaração geral para envio de documentos nem lista geral de ações. O sistema aplica as consequências que mudam o resultado somente após o resultado definitivo dos recursos cabíveis, também à pessoa da reserva (UNI-REQ-0501 e UNI-REQ-0502).

| Consequência | Efeito |
|---|---|
| Eliminação do processo | A pessoa é eliminada após os procedimentos e o resultado definitivo dos recursos cabíveis. |
| Retirada da modalidade | A pessoa perde a modalidade em questão e continua nas demais modalidades em que concorre segundo a inscrição e na ampla concorrência (Edital 50/2026; as modalidades que cada causa retira estão no UNI-REQ-0641). A modalidade em questão é a modalidade de vaga que exige a condição não comprovada e em que a pessoa concorre. |
| Retirada do acréscimo | A pessoa perde somente o acréscimo do Fator de Atenuação das Desigualdades de Acesso, permanece nas modalidades e não é eliminada por essa perda. Na habilitação, a habilitação é indeferida naquela chamada e a nota sem acréscimo vale a partir da chamada seguinte (UNI-REQ-0496 e UNI-REQ-0498). |
| Sem efeito no resultado | O que foi exigido continua avaliado e validado pela banca; o não envio, a ausência ou a não aceitação não muda o resultado da pessoa candidata. |

A exigência documental não declara reenvio. Planejado (uniplus-api#3220): quem analisa um documento pode pedir que a pessoa candidata o reenvie, com data limite e motivo opcional, antes do resultado final e em fase cujo tipo permite o pedido; o pedido é para aquela pessoa e aquele documento, e não abre período para as demais (UNI-REQ-0566 e UNI-REQ-0567). A permissão é configurável por tipo de fase, e a carga inicial a traz ligada para a habilitação. Se a fase publicada permitir o pedido, durante o prazo de envio da habilitação quem analisa acompanha os documentos já enviados e pode pedir o reenvio, com data limite e motivo opcional. O pedido e o reenvio devem ocorrer dentro do prazo de envio; a data limite do pedido não pode ultrapassar esse prazo e também respeita o limite do resultado final (UNI-REQ-0581 e UNI-REQ-0569). Sem reenvio até a data limite, vale o documento enviado antes, e o pedido de reenvio não é consequência (UNI-REQ-0571).

Um grupo de alternativas tem sua própria consequência e sua própria base legal (UNI-REQ-0070 e UNI-REQ-0521), exceto com «Sem efeito no resultado», que não exige base legal nem conta para a cobertura legal, mesmo quando obrigatório. Se o grupo aceita um documento ou outro e uma alternativa o atende, a falta da outra não produz consequência. Em um grupo que exige todos os itens, valem as consequências declaradas para os itens não atendidos. Enquanto o dado que dispara uma exigência ainda não pode ser resolvido, ela fica bloqueada e não apresenta consequência (UNI-REQ-0070 e UNI-REQ-0077).

A consequência deve ser coerente com a oferta do processo. Retirar a modalidade exige que haja modalidade em questão e que a oferta tenha ampla concorrência, pois quem perde a modalidade continua nas demais modalidades em que concorre segundo a inscrição e na ampla concorrência (UNI-REQ-0501 e UNI-REQ-0518). Retirar o acréscimo pode ser declarado para qualquer exigência, desde que o processo ofereça esse acréscimo (UNI-REQ-0519). Exceto a retirada do acréscimo e «Sem efeito no resultado», a consequência de uma exigência ou de um grupo também precisa ser a mesma que a modalidade de vaga alcançada declara para a pessoa indeferida, quando ela declara (UNI-REQ-0523). A publicação recusa a configuração incoerente com a oferta ou com a modalidade; nas recusas por incoerência com a oferta, a consequência não é retirada nem ajustada em silêncio (UNI-REQ-0518).

### Habilitação e chamadas

O edital define a quantidade de pessoas da reserva por vaga em cada chamada; zero desliga a reserva e a primeira chamada também pode ter reserva (UNI-REQ-0354 e UNI-REQ-0355). A convocação respeita a ordem de classificação. Para cada chamada com reserva, o edital deve escolher, sem valor padrão, entre a reserva assumir na mesma chamada e apenas antecipar a habilitação; a configuração que declara reserva para a chamada sem essa escolha é recusada ao ser gravada e o processo não é publicado sem ela; somente o documento do rascunho aceita a falta, como aviso (UNI-REQ-0505). A escolha só existe em chamada com quantidade de reserva maior que zero; informá-la com quantidade zero é recusado (UNI-REQ-0508). Na primeira opção, a pessoa da reserva pode ser homologada e assumir uma vaga liberada na própria chamada, conforme as regras da chamada; se não assumir, segue a opção do edital sobre continuar aguardando (UNI-REQ-0434). Na segunda, ela entrega documentos e passa pelas bancas exigidas; se cumprir as exigências, fica com a documentação deferida, sem ser homologada como apta à matrícula nem assumir vaga nessa chamada. A vaga que sobrar vai à chamada seguinte, que classifica novamente as pessoas que continuam concorrendo, inclusive quem perdeu o acréscimo, com a nota recalculada. A pessoa da reserva segue a opção do edital: volta a concorrer se continuar aguardando ou fica fora das chamadas seguintes se encerrar a participação (UNI-REQ-0434). A documentação deferida é aproveitada, observadas as exigências de documentos (UNI-REQ-0353). No "PSR 2027" e no edital de Medicina 2027, toda chamada com cadastro de reserva usa a opção de apenas antecipar a habilitação; a outra opção continua existindo como configuração do edital (decisão do líder técnico em 27/11/2026, com o diretor do Centro de Gestão Acadêmica, depois de conversa com o Centro de Processos Seletivos, em substituição à resposta de 18/11/2026 e ao item 7.7 da minuta). A aplicação das duas opções na execução das chamadas é regra decidida ainda não implementada na API (uniplus-api#2955).

O recurso da habilitação segue o efeito suspensivo configurado: todos os recursos, nenhum ou decisão da unidade. Sem suspensão ativa, a chamada seguinte pode ser publicada, respeitado o cronograma; a vaga em disputa segue a guarda configurada (UNI-REQ-0348, UNI-REQ-0440 e UNI-REQ-0441). A pessoa que perde somente o acréscimo volta a concorrer na ordem da nota recalculada na chamada seguinte; quem ainda não foi convocado mantém o acréscimo provisoriamente. O recurso deferido mantém o acréscimo e permite habilitação na própria chamada, atendidas as demais exigências e havendo vaga (UNI-REQ-0496 a UNI-REQ-0500).

O edital declara na configuração do processo se prevê a manifestação de interesse e se exige confirmação a cada chamada; sem declaração, a manifestação não é prevista (UNI-REQ-0507). Quando prevista, há uma manifestação inicial depois da primeira chamada, no prazo definido na publicação de cada chamada, e ela vale para as seguintes. Quem volta a aguardar não manifesta novamente, salvo quando a configuração exigir confirmação a cada chamada, caso em que a pessoa confirma o interesse também em cada chamada seguinte (UNI-REQ-0503). O registro da manifestação, o prazo e a perda do direito são regra decidida ainda não implementada na API (uniplus-api#3026).

### 9.4 Base legal

Cada exigência pode ter uma ou várias bases legais (federal, estadual, municipal, norma interna ou o próprio edital), cada uma com situação pendente ou resolvida. A publicação exige pelo menos uma base legal resolvida para todo documento que pode determinar o resultado (obrigatório ou com consequência), conforme UNI-REQ-0059. Com «Sem efeito no resultado», a parte não exige base legal nem conta para a cobertura legal, mesmo quando obrigatória. Assim, nenhuma exigência que afeta o candidato entra em vigor sem embasamento registrado e rastreável.

### 9.5 Formato, tamanho e validade

- Formatos e tamanho — cada exigência define quais formatos de arquivo aceita e o tamanho máximo (geral ou por formato). Alternativamente, pode aceitar qualquer formato com um limite padrão; na inscrição, "qualquer formato" significa PDF, JPEG e PNG, os únicos configuráveis (seção 6.3).
- Idade de emissão — cada exigência pode definir um prazo de emissão em dias, meses ou anos. Conforme a configuração do edital, um documento fora desse prazo é recusado ou aceito com aviso a quem analisa (`UNI-REQ-0066`). A exigência também pode pedir um documento válido e definir se um documento vencido é recusado ou aceito com aviso a quem analisa (`UNI-REQ-0493`). Casos como o laudo de deficiência permanente (que não expira) são tratados por configuração — pela combinação do tipo de deficiência declarado —, sem regra especial embutida no sistema.

> Exemplo completo — quitação militar. Um processo seletivo pode exigir o comprovante de quitação militar apenas de homens brasileiros (nato ou naturalizado), não indígenas, de 18 a 45 anos. O administrador monta essa condição combinando os dados sexo, nacionalidade, cor/raça e faixa etária. Um candidato estrangeiro, ou indígena, ou fora da faixa etária, simplesmente não terá esse documento exigido. Nada disso está fixo no sistema — é tudo configuração do processo seletivo. Observação: este exemplo usa o dado cor/raça, que hoje só é coletado de egressos de escola pública. Para que uma exigência baseada em cor/raça alcance todos os candidatos, é preciso decidir se esse dado deve ser coletado de todos — ponto em aberto listado no aviso do início do documento.

---

## 10. Recursos e matrícula por decisão judicial

Estas regras pertencem majoritariamente a etapas futuras, mas sua informação de base é configurada e congelada desde já na publicação, porque o processo seletivo precisa declarar como cada instância de recurso se comporta.

> **Recurso e efeito suspensivo** (`UNI-REQ-0080`, `UNI-REQ-0081`, `UNI-REQ-0440` e `UNI-REQ-0451`). O Uni+ conduz a 1ª instância de recurso (abre o prazo, recebe a interposição, registra o julgamento) e, quando a configuração do recurso admite instância superior, também a 2ª instância, julgada por uma banca de 2ª instância prevista no edital (`UNI-REQ-0454`); a instância judicial fica fora do sistema e não é configurada. A configuração do recurso, de fase ou de etapa, declara para a 1ª instância, obrigatoriamente e sem valor padrão, uma de três opções de efeito suspensivo: para todos os recursos, sem efeito suspensivo, ou a unidade responsável pela fase de origem do ato recorrido decide em cada recurso. A 2ª instância sempre suspende. O efeito suspensivo não tem prazo próprio: na opção para todos os recursos, o prazo de interposição aberto já bloqueia, e o bloqueio termina no fim do prazo, se ninguém recorre, ou na decisão e no definitivo, se há recurso; na opção em que a unidade decide, só a concessão bloqueia; sem efeito suspensivo, nada bloqueia. A 2ª instância sempre suspende. O que ele faz é regra dos UNI-REQ-0444 a UNI-REQ-0450. A guarda da vaga em disputa é regra separada, declarada pela configuração do recurso (`UNI-REQ-0348`). O comportamento é o mesmo em qualquer fase e em qualquer módulo: o que muda é só a declaração de cada configuração do recurso — nunca tratamento diferente embutido no sistema por módulo.

Detalhes de negócio úteis à análise:

- Recurso por fase ou por etapa (`UNI-REQ-0080`). Toda fase ou etapa que publica um resultado preliminar pode abrir o seu período de recurso, com prazo, efeito suspensivo, guarda da vaga e, quando admite instância superior, prazo da 2ª instância próprios. A fase tem no máximo um período. A etapa pode ter mais de um, porque pode publicar mais de um resultado preliminar: a prova, por exemplo, divulga um gabarito preliminar e, depois, o resultado preliminar da prova, e cada um tem o seu prazo. Em qualquer caso há no máximo um período por fato recorrível — por resultado preliminar publicado —, porque dois períodos para o mesmo fato deixariam o prazo ambíguo. Exemplo: um edital cuja habilitação tem três etapas para públicos diferentes, cada uma com resultado preliminar e recurso de dois dias úteis; numa delas, o tipo da banca avaliadora encerra o recurso na 1ª instância, sem instância superior. Cada etapa publica o seu resultado preliminar e abre o seu período de dois dias úteis. Montá-las como um único período da fase, com um prazo para as três, não é o que o edital diz. Já no edital de Medicina, cada chamada é uma fase, e a habilitação indeferida em qualquer das etapas dela tem um só recurso, de dois dias úteis, sem instância superior; o período é o da fase, um por chamada, e as etapas da habilitação não abrem períodos próprios.
- Quando começa cada prazo de recurso (`UNI-REQ-0115`). O prazo da 1ª instância tem como referência a publicação do resultado preliminar indicado na configuração; antes dela não se apresenta recurso (`UNI-REQ-0269`). O recurso aparece somente para quem tem direito segundo a opção do edital (`UNI-REQ-0270`). Na 2ª instância, quando houver, a referência é a publicação do indeferimento ao candidato pela presidência da banca (`UNI-REQ-0451`). A leitura individual não inicia prazo e a configuração não oferece escolha do evento inicial (`UNI-REQ-0115`).
- Etapa com nota do ENEM. A etapa cuja nota vem do ENEM não tem publicação prevista nem abre período para recurso contra ato publicado. O recurso coletivo sobre a lista geral é o da fase, que publica o resultado.
- Instância superior definida pela configuração do recurso (`UNI-REQ-0080`, `UNI-REQ-0081`, `UNI-REQ-0451` e `UNI-REQ-0454`). Decisão do líder técnico de 18/10/2026, revista em 20/11/2026: a configuração do recurso, da fase ou da etapa, define se cabe recurso à Câmara, a instância superior. Se admite, a configuração do recurso declara obrigatoriamente o prazo para recorrer em 2ª instância e a fase ou a etapa prevê uma banca de 2ª instância. Se não admite, a decisão da primeira instância é final, essa configuração não declara prazo da 2ª instância e não exige a banca de 2ª instância (a banca é exigida na fase ou na etapa quando pelo menos uma configuração admite 2ª instância), e o registro de recurso em instância superior é recusado. Exemplos: a configuração do recurso da etapa cuja banca avaliadora é de tipo que encerra o recurso na 1ª instância não admite (a decisão é final no Uni+); a configuração do recurso contra o resultado da classificação admite; a instância judicial não é configurada.
- Há dois prazos de recurso: o prazo para o candidato recorrer na 1ª instância (contado a partir da publicação do ato recorrido, que é o evento que inicia o prazo) e, quando a configuração do recurso admite instância superior, o prazo para recorrer em 2ª instância (`UNI-REQ-0451`), contado a partir da publicação do indeferimento ao candidato. O efeito suspensivo não tem prazo: o bloqueio termina conforme a opção declarada, e a 2ª instância sempre suspende. Cada prazo é um par valor-unidade com convenção de contagem explícita, e os dois usam as mesmas unidades. **O prazo de recurso, o de interposição e o da 2ª instância, corre exclusivamente em dia útil** — é o prazo do candidato, e tempo que passa quando ele não tem como agir não pode consumi-lo: aceita dias úteis (valor inteiro) ou horas, contando, nas duas unidades, só os instantes situados em dia útil, e recusa dia corrido, porque declará-lo seria aceitar que o prazo encolha ao calhar de cair em feriado. Dia útil é o dia civil inteiro no fuso institucional congelado na versão publicada (`UNI-REQ-0111`), e feriado é o dia completo — não é horário comercial. Duas resoluções ficam a cargo do **algoritmo de contagem** que o processo declara, escolhido entre os nomeados no catálogo: o que acontece quando o ato é publicado em dia não útil, e o que "um dia útil" significa quando o evento que inicia o prazo não cai à meia-noite. É justamente isso que distingue um algoritmo de outro, e é por isso que o processo seletivo declara qual usa em vez de o sistema eleger uma leitura para todos. As contagens que distinguem dia útil de dia não útil — todo prazo de recurso, em dias úteis ou em horas — exigem calendário de dias úteis vigente cadastrado E um algoritmo de contagem declarado pelo processo, escolhido entre os nomeados no catálogo — é ele que define como o instante que inicia o prazo, em dia não útil, se resolve —, com os dois congelados junto: do calendário, a lista de dias não úteis copiada por valor, com identificador e versão do dataset guardados ao lado só como rastreio; do algoritmo, o código, a versão e o hash. Ambos podem mudar depois da publicação — e o dataset de calendário que deixa de ser vigente pode até ser removido do cadastro —, de modo que, sem prender o conteúdo ao momento do congelamento, um recurso já em curso fecharia num instante diferente do prometido, ou não teria como ser recontado. As três convenções de contagem disponíveis estão declaradas em `UNI-REQ-0112`; a publicação é recusada só quando falta o calendário de dias úteis vigente ou a convenção de contagem que a contagem exige (`UNI-REQ-0081`); a contagem nunca é aproximada em silêncio, e a que tem calendário e convenção declarados é publicável. Quando o efeito suspensivo termina, em cada opção, é regra dos UNI-REQ-0444 a UNI-REQ-0450.
- O alcance do bloqueio depende do objeto do recurso: um recurso de efeito coletivo trava o processo inteiro; um recurso individual trava apenas a parte afetada (curso, modalidade ou a vaga em disputa). Duas regras valem à parte. Primeira: enquanto houver suspensão ativa, a fase seguinte não começa para ninguém (`UNI-REQ-0444`), mesmo que só um recurso esteja pendente. Segunda: dentro da fase de origem, já em andamento, na opção de efeito suspensivo para todos os recursos, enquanto o prazo geral está aberto ficam impedidos os atos que não se desfazem em toda a fase, inclusive em outro curso da mesma fase; depois do fim do prazo geral, esses atos ficam impedidos só nos itens contestados. Essa derivação não é configurável por fase nem congelada — é regra estrutural, a mesma antes e depois de qualquer retificação.
- Uma retificação publicada no meio do caminho não retroage sobre recurso já em curso: o prazo de interposição da 1ª instância, a escolha do efeito suspensivo e a guarda da vaga que governam o recurso, com suas convenções de contagem, são os vigentes quando o período para apresentar recurso abriu — a publicação do ato recorrido —, nunca os vigentes na interposição ou no julgamento; o prazo e o direito de recorrer em 2ª instância seguem a versão vigente quando o indeferimento da 1ª instância foi publicado ao candidato (`UNI-REQ-0451` e UNI-REQ-0481), e não a da abertura do primeiro período. Um recurso contra um ato publicado já sob a regra retificada é regido pela regra nova; não é congelamento perpétuo do processo, é imunidade retroativa por ato (`UNI-REQ-0093`). Sempre que a versão que rege o recurso (a vigente na publicação do ato recorrido) não tem configuração de recurso para ela, da fase ou da etapa — porque nunca houve período, ou porque uma retificação anterior deixou de configurá-la —, uma interposição nesse período é recusada com erro nomeado, nunca aceita silenciosamente sem bloqueio (`UNI-REQ-0094`). Irreversibilidade do ato não entra nessa garantia: é classificação do cadastro do tipo de ato, não configuração do processo seletivo que uma retificação possa mudar.
- O que já precisa ser configurado e registrado na entrega atual. Embora o processamento do recurso seja etapa futura, a informação que o alimenta é configurada e registrada desde a publicação: para cada período de recurso, de fase ou de etapa, a publicação do processo seletivo registra o prazo de interposição da 1ª instância, a escolha do efeito suspensivo da 1ª instância, a guarda da vaga e, quando a configuração do recurso admite instância superior, o prazo da 2ª instância — os prazos com convenção de contagem explícita, em dias úteis ou horas de dia útil, nunca em dias corridos —, a localidade cujo calendário rege a contagem e o fuso em que o dia civil começa e termina (`UNI-REQ-0111`), a primeira informada no cadastro e obrigatória em todo processo, o segundo aplicado pelo sistema e congelado na publicação. As contagens que distinguem dia útil de não útil — todo prazo de recurso — dependem de calendário vigente cadastrado e de algoritmo de contagem declarado (faltando qualquer um dos dois, a publicação é recusada). Sem esses campos registrados, o mecanismo futuro não teria como saber o que suspender nem reconstruir a garantia de não retroatividade para processo publicado antes de o mecanismo existir — por isso um período de recurso publicado sem eles é recusado, assim como o é qualquer processo publicado sem localidade, e o que admite instância superior sem o prazo da 2ª instância também; uma fase ou etapa sem período de recurso simplesmente não os tem. O fundamento do prazo de interposição está aprovado: é a publicação do processo seletivo que o fixa (`UNI-REQ-0095`). O que ainda bloqueia é mais estreito — publicar processo real **que dependa de efeito suspensivo configurado** aguarda a confirmação jurídica daquela garantia (`UNI-REQ-0117`), independentemente de os campos acima estarem completos. Configuração na entrega atual.

> Matrícula compulsória por decisão judicial final (`UNI-REQ-0082`). Quando, no Ingresso, a instância judicial não bloqueia e a vaga é ocupada, mas depois uma decisão judicial final reconhece o direito do candidato — tipicamente com o curso já em andamento —, a universidade o matricula em vaga supranumerária (adicional ao quadro), após cumpridas as fases de habilitação e verificação documental. O quadro de vagas não é alterado, ninguém é desclassificado e a classificação permanece íntegra. É ato excepcional, auditável, com a própria decisão judicial como base legal.

## 11. Proteção de dados e nome social

Por ser sistema de autarquia federal que trata dados pessoais sensíveis de candidatos, o Uni+ observa a LGPD desde a base:

- Minimização na divulgação. Por padrão, as divulgações públicas expõem o mínimo (o número de inscrição). Ampliar para o nome abreviado (iniciais + último sobrenome) dispensa justificativa, por ser a prática recomendada; ampliar para o nome completo exige justificativa, que fica registrada na versão congelada do processo seletivo.
- Registros de acesso e ocultação de dados sensíveis. O acesso a dados sensíveis é auditável, e dados pessoais (CPF, nome, documentos) são ocultados nos registros operacionais do sistema.
- Nome social (`UNI-REQ-0032`). Sempre que o nome é exibido, o nome social tem prioridade sobre o civil, em telas, listas e documentos.
- Nome social da conta (`UNI-REQ-0153`). O nome social é dado da conta: o titular o mantém em Meu perfil, e a inscrição usa o da conta quando o candidato escolhe usar nome social. O comprovante registra a escolha, e a inscrição segue com o nome social do envio até ser refeita. O nome social não é cifrado.
- Retenção de documentos. O prazo de guarda e expurgo dos documentos segue a Tabela de Temporalidade das instituições federais de ensino e a orientação do Encarregado de dados e do jurídico. A confirmar antes da produção.

---

## 12. Catálogo de regras de negócio

Consolidação das regras institucionais. O enunciado público e o mapeamento para os requisitos de cada uma vivem na página de [regras de negócio](../regras-negocio/conceitos.mdx). As regras marcadas como etapa futura têm sua configuração de base já prevista na entrega atual; apenas o processamento é posterior.

| Requisito | Regra | Enunciado | Situação |
|---|---|---|---|
| `UNI-REQ-0031` | Inscrição única por CPF | Um CPF só pode ter uma inscrição ativa (rascunho ou enviada) por processo e nível de ensino, e a cancelada não conta; o registro canônico ainda permite nível distinto, enquanto a confirmação posterior de Jairo (“Sempre do mesmo nível. Nunca misturados”), preservada no UNI-REQ-0179, aguarda reconciliação em refinamento separado. | Entrega atual; reconciliação pendente |
| `UNI-REQ-0032` | Prioridade do nome social | Nome social tem prioridade absoluta em listas públicas e documentos de identificação. | Entrega atual |
| `UNI-REQ-0028` | Documentos obrigatórios | Inscrição bloqueada sem os documentos obrigatórios aplicáveis ao caso do candidato. | Entrega atual |
| `UNI-REQ-0024`, `UNI-REQ-0045` | Precedência de opções de curso | Vagas de 1ª opção de curso são processadas primeiro; as remanescentes são realocadas para a 2ª opção. O remanejamento entre modalidades é regra própria, do preenchimento das vagas (`UNI-REQ-0056`), não parte da precedência das opções de curso. | Etapa futura |
| `UNI-REQ-0015`, `UNI-REQ-0046` | Fator de Atenuação das Desigualdades de Acesso | Fator de Atenuação das Desigualdades de Acesso, que cada processo declara se aplica ou não (a declaração é obrigatória para publicar), com percentual configurável por processo seletivo, aplicado sobre a nota final; sem comprovação de elegibilidade, o candidato é reclassificado sem o fator (não eliminado). | Etapa futura |
| `UNI-REQ-0033` | Cancelar e refazer | O candidato pode cancelar a inscrição enviada antes do encerramento, com registro de quem cancelou, da data e do motivo (opcional para o candidato). | Entrega atual |
| `UNI-REQ-0047` | Lista de espera | Inserção na lista de espera durante a classificação, conforme a opção indicada na inscrição (UNI-REQ-0584). | Etapa futura |
| `UNI-REQ-0019` | Congelamento por processo seletivo na publicação | Todos os parâmetros ficam congelados na publicação do processo seletivo; alterações retroativas são proibidas e atualizações globais valem só para processos futuros. | Entrega atual |
| `UNI-REQ-0080` | Recurso e efeito suspensivo | 1ª instância no sistema; 2ª instância julgada no Uni+ por banca própria, quando a configuração do recurso a admite (a instância judicial é externa e não é configurada). Escolha do efeito suspensivo obrigatória só para a 1ª instância, por período de recurso (de fase ou de etapa), entre três opções; a 2ª instância sempre suspende; cada configuração do recurso declara se admite instância superior e, se admite, o prazo da 2ª instância. | Base configurada |
| `UNI-REQ-0082` | Matrícula compulsória | Decisão judicial final que reconhece direito a vaga ocupada gera matrícula em vaga supranumerária, sem alterar o quadro nem a classificação. | Etapa futura |

### 12.1 Requisitos e regras derivadas (rastreabilidade)

Para rastreabilidade, cada regra acima e cada comportamento descrito neste documento têm um requisito correspondente com código estável (`UNI-REQ-NNNN`, aqui abreviado `REQ-NN`), verificável na [tabela de requisitos](../requisitos/index.mdx). Os principais:

| Requisito | Título | Descrição em negócio |
|---|---|---|
| `REQ-14` | Configuração do processo | Configurar um processo em rascunho: etapas, vagas, modalidades, critérios, Fator de Atenuação, atendimento, documentos e formulário. |
| `REQ-15` | Etapas, critérios e Fator de Atenuação | Configurar etapas pontuadas, pesos, critérios de desempate e Fator de Atenuação das Desigualdades de Acesso. |
| `REQ-16` | Documentos por condição e fase | Configurar documentos exigidos por condição sobre dados do candidato e por fase do processo. |
| `REQ-17` | Formulário configurável | Formulários do processo ligados às fases do cronograma (inscrição, pedido de isenção, habilitação e outros), a partir de modelos, com campos condicionais. |
| `REQ-19` | Publicação com cópia congelada | Publicar o processo seletivo, criando a cópia oficial imutável da configuração e emitindo o edital. |
| `REQ-21 / 22` | Retificação e bloqueio de edição | Alterar processo seletivo publicado só por retificação (novo ato que aponta o retificado, nova versão congelada); edição direta bloqueada. |
| `REQ-23` a 33 | Ciclo da inscrição previsto | Rascunho, envio, opções de curso, concorrência dupla, atendimento, documentos, comprovante, unicidade, nome social, cancelamento. |
| `UNI-REQ-0056` | Preenchimento das vagas | Congelado na versão publicada: a ordem de ocupação das modalidades e o quadro de remanejamento, com os destinos de cada modalidade na ordem. É distinto da precedência das opções de curso. |
| `REQ-57` a 71 | Documentos exigidos (detalhe) | Aplicabilidade geral/condicional, condições, base legal, formatos e idade, documentos alternativos, consequências, repetição por entidade e congelamento do conjunto. |
| `REQ-72` a 78 | Coleta e cálculo de cotas | Autodeclaração mais opção de concorrer, campos condicionais, não se aplica versus pendente, cálculo de modalidade pela Lei de Cotas e ordem de coleta. |
| `REQ-80`, `81`, `93` a `95` e `82` | Recurso e matrícula | Prazos do recurso, efeito suspensivo e guarda da vaga registrados na versão publicada, mecanismo do efeito suspensivo, anti-retroatividade por versão do ato, recusa nominal sem configuração de recurso, dependência de base legal e matrícula compulsória. |

---

## 13. Escopo: entrega atual e etapas futuras

| Capacidade | Situação | Observação |
|---|---|---|
| Cadastros de base (cursos, unidades, modalidades, tipos de documento, cidades/campus) | Entrega atual | Fundação para configurar o processo. |
| Configuração do processo (etapas, vagas, cotas, Fator de Atenuação, atendimento) | Entrega atual | Tudo editável enquanto rascunho. |
| Documentos exigidos por condição e fase | Entrega atual | Inclui base legal, consequências e documentos alternativos. |
| Coleta de dados e cálculo de modalidades | Entrega atual | Formulário condicional e composição da Lei de Cotas por configuração. |
| Publicação do processo seletivo e congelamento | Entrega atual | Cópia oficial imutável; emissão do edital; retificação como novo ato que aponta o retificado, com nova versão congelada. |
| Inscrição do candidato (rascunho a comprovante) | Etapa futura | Requisitos aprovados; ainda não há agregado de inscrição implementado. |
| Homologação documental (deferir/indeferir) | Etapa futura | Consome a configuração congelada. |
| Ensalamento e locais exatos de prova | Etapa futura | — |
| Lançamento de notas por etapa | Entrega atual, em desenvolvimento | Começa pelas notas do ENEM, pelo arquivo do INEP (UNI-REQ-0174); as demais origens entram pela mesma avaliação (UNI-REQ-0043). |
| Processamento de classificação, remanejamento, desempate, Fator de Atenuação e resultado | Etapa futura | O preenchimento das vagas já está congelado na versão publicada; esta etapa ocupará as vagas na ordem de ocupação e remanejará pelo quadro de remanejamento. |
| Recursos administrativos | Etapa futura | Base do recurso já configurada: prazos, efeito suspensivo e guarda da vaga (`UNI-REQ-0080`). |
| Habilitação e chamadas de vagas (Ingresso/CGA) | Etapa futura | Fronteira com o módulo Ingresso. |

### 13.1 Acompanhamento administrativo dos processos

O PO aprovou o percurso painel de processos → página do processo, com somente
a aba Acompanhamento, sem abas futuras em construção. O
público autorizado aos indicadores e operações protegidas é formado pelos
servidores da unidade responsável pelo processo com permissão correspondente na unidade dona (UNI-REQ-0176/0177).
A unidade responsável pelo processo seletivo (qualquer unidade, como o CEPS) o conduz, e cada fase fica com a unidade responsável por ela; a CGA (antigo CRCA) é unidade distinta,
responsável, por exemplo, por habilitação, matrícula, envio ao SIGAA e atividades acadêmicas
correspondentes. O vínculo com qualquer setor não concede permissão. A leitura da identificação e
configuração do processo publicado é aberta na API, inclusive sem token, pelo
recurso existente; ações, inscrições, documentos, análises e notas mantêm
autorização própria. O backoffice exige autenticação, e entrar no painel não
concede essas operações. O rascunho de processo só pode ser lido por quem tem
permissão de configurar na unidade dona, sem autorização automática por autoria,
papel genérico, concessão em outra unidade ou acesso apenas ao acompanhamento
(UNI-REQ-0327). Sem a concessão aplicável, não aparece na lista e o acesso direto
responde como inexistente. O primeiro incremento prevê navegação e estrutura;
fora de rascunho, indicadores exigem a permissão de acompanhar na unidade dona.
Em rascunho, quem configura nessa unidade consulta os três valores zero, e quem
só acompanha não vê o processo. Impedimentos de atuação continuam aplicáveis.
Essa sequência é planejamento, não comprovação de entrega.

As situações em inscrição, em homologação das inscrições, em avaliação e em período de recurso
podem ocorrer simultaneamente, com consulta por qualquer filtro aplicável.
Antes da primeira fase, mostrar Aguardando início; nos intervalos, Entre etapas.
Cancelados continuam consultáveis e identificados (UNI-REQ-0178).

A situação temporal do painel é distinta do encerramento formal. O PO indicou
inicialmente o término da última fase do cronograma, mas o LT informou depois
que a conclusão depende do CRCA (atual CGA) e orientou obter a definição com a Rebeca, no
setor. O critério de Encerrado permanece pendente dessa validação. Os formatos
automático e administrativo, com justificativa obrigatória no administrativo,
são proposta do LT a validar com a CGA. Também dependem dessa definição o
gatilho de conclusão, os usuários autorizados e a apresentação entre o fim do
cronograma e a conclusão pela CGA, sem presumir situação intermediária. A
consulta não efetiva encerramento.

O PO aprovou em 28/10/2026 três indicadores (UNI-REQ-0179): **Inscrições**
(enviadas e não canceladas), **Inscritos** (pessoas distintas por CPF nesse conjunto) e
**Rascunhos** (não enviados e não descartados). Não há contador adicional de
canceladas ou enviadas. Reenvios, opções e modalidades não multiplicam os
totais globais; correção pendente não conta como novo rascunho. O PO confirmou
que processos nunca misturam níveis de ensino; o exemplo de inscrições em níveis
diferentes no mesmo processo não integra o aceite. Sob a unicidade vigente por
CPF e processo, Inscrições e Inscritos têm o mesmo valor, mantendo conceitos
próprios e sem expor o CPF dos candidatos nos agregados.

Rascunhos apresenta “Em preenchimento” com inscrições abertas, “Não enviados”
após o encerramento das inscrições e “Inscrições ainda não enviadas” antes da
abertura, sem formulário ou sem versão divulgada. A janela da versão divulgada
considera prorrogações por retificação. Ausência de versão divulgada não torna
o processo inexistente; falhas são apresentadas como erro, sem zeros ou descrição
de sucesso inventados. A descrição trata do período de inscrição, sem deduzir
encerramento formal do processo.

Distribuições, situações, próximos prazos, agregados dos cartões e encerramento
permanecem em entregas próprias, independentes dos três quantitativos. As
distribuições
usam a última versão enviada válida das inscrições enviadas e não canceladas,
separando primeira e segunda opção e modalidades por oferta. O rascunho descartado deixa de existir e fica fora de consultas e contagens
(UNI-REQ-0169; decisão do líder técnico em 29/11/2026, uniplus-api#3264).

A relação nominal (UNI-REQ-0328), filha do UNI-REQ-0176, permanece proposta a
validar, separada dos relatórios: filtros por situação (Enviada, Rascunho e
Cancelada), curso/oferta em ambas as opções, identificação da opção, CPF
mascarado como `***.999.999-**` apenas com a permissão específica, e autorização
própria no servidor. Aplica-se o
[UNI-REQ-0208 da main](https://github.com/unifesspa-edu-br/uniplus-developers/blob/main/src/data/produto/requisitos-mvp-selecao.ts):
consultar inscrições não libera todos os dados; cada dado segue sua classificação
congelada e a permissão correspondente. Nomes exigem a permissão aplicável,
dados sem permissão são omitidos sem indício e classificação desconhecida segue
a proteção do sensível. A proposta não acrescenta revelação de CPF; cada inscrição
exibida segue o registro de acesso antes da entrega previsto no UNI-REQ-0203.
Canceladas podem
aparecer nessa relação sem entrar nos indicadores. O recorte nominal, campos,
ordenação e detalhamento da autorização ainda dependem de validação. Para os
relatórios do UNI-REQ-0180, a orientação é de formatos fixos nesta etapa, com
configuração pelo usuário adiada.

As regras confirmadas, necessidades de relatórios e notas ainda a refinar,
dependências de implementação e roteiro de validação estão em
[Acompanhamento administrativo](../acompanhamento-administrativo.mdx).
A aprovação dessas necessidades não comprova disponibilidade no ambiente.

## 14. Conformidade legal

O detalhamento por norma vive na página de [conformidade legal](../conformidade-legal/index.mdx); o quadro abaixo resume como o módulo Seleção atende cada uma.

| Norma | O que exige e como o sistema atende |
|---|---|
| LGPD (Lei 13.709/2018) | Proteção e minimização de dados pessoais e sensíveis; auditoria de acesso; ocultação de dados nos registros; divulgação minimizada por padrão. |
| Lei de Cotas (12.711/2012, atualizada pela 14.723/2023) | Reserva de vagas por modalidade, concorrência dupla e remanejamento por configuração congelável; o sistema aplica as regras R0–R9 configuradas para a Lei de Cotas da mesma forma em todos os tipos de processo. |
| LBI (Lei 13.146/2015) | Inclusão da pessoa com deficiência e atendimento especializado configurável e solicitável na inscrição. |
| Decretos nº 9.508/2018 e nº 3.298/1999 | Referência, tomada dos concursos públicos, para a comprovação da condição: o edital exige, na inscrição, o laudo médico de cada condição declarada por quem solicita atendimento especializado. |
| Lei nº 13.872/2019 | Referência, tomada dos concursos públicos, para o direito da lactante de amamentar durante a prova: o edital exige a certidão de nascimento da criança na inscrição, para o CEPS preparar a sala. |
| Lei 14.129/2021 (Governo Digital) | Serviço digital, transparência e reprodução fiel do resultado, garantida pelo congelamento na publicação. |
| Gov.br / Acessibilidade (Portaria SEI-MCOM 540/2020; IN SGD/ME 94/2022) | Uso do Design System do Gov.br e acessibilidade WCAG 2.1 AA / e-MAG (obrigação de autarquia federal). |
| Resoluções Unifesspa (414/2020, 326/2019, 184/2017, 183/2017) | Normas internas que embasam exigências e procedimentos, registradas como base legal das exigências documentais. |

---

Este documento descreve o comportamento de negócio esperado do módulo Seleção e serve de base para o refinamento de requisitos, a redação de critérios de aceite e a homologação. As regras aqui apresentadas derivam da especificação funcional do projeto e da legislação aplicável. Divergências entre este texto e a legislação vigente devem ser resolvidas em favor da lei, com registro de ajuste.
