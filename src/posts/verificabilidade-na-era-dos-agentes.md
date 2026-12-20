---
layout: layouts/post.njk
title: "Verificabilidade na era dos agentes"
metaTitle: "Verificabilidade na era dos agentes"
metaDesc: "O que as discussões recentes na Perplexity, na OpenAI e na Anthropic nos dizem sobre o comportamento dos agentes e a verificabilidade dos serviços e das organizações."
date: 2026-12-20
draft: true
tags:
  - agentes
  - bdad
  - confiança
  - verification
  - design
lang: "pt-BR"
---
*O que as discussões recentes na Perplexity, na OpenAI e na Anthropic nos dizem sobre o comportamento dos agentes e a verificabilidade dos serviços e das organizações.*

Há alguns meses, venho escrevendo sobre confiança em serviços que utilizam agentes de inteligência artificial. Uma questão recorrente nessa pesquisa é como podemos conferir o que um agente fez sem depender apenas do que aparece em uma interface de chat.

Imagine pedir a um agente do seu banco que cancele um pagamento agendado. Alguns segundos depois, ele informa que o pagamento foi cancelado.

É uma afirmação sobre o estado de uma transação financeira. Precisamos poder confirmar se o cancelamento aconteceu, qual pagamento foi cancelado, se o agente tinha autorização para fazê-lo e se a operação foi efetivamente concluída. O cliente não precisa examinar todos esses registros, mas eles precisam existir.

Em *Desenhando Confiança*, proponho a seguinte definição:

> Verificabilidade é a qualidade de uma afirmação, decisão ou ação cuja base relevante pode ser examinada por caminhos proporcionais ao seu impacto. Algo verificável não é necessariamente verdadeiro, correto ou justo. Significa que existem meios para examiná-lo.

Na minha pesquisa, o comportamento dos agentes é o ponto de partida para discutir verificabilidade. Mas a questão é maior do que isso. Para verificar um cancelamento, por exemplo, precisamos examinar também o estado do pagamento no sistema financeiro e as regras que governam a operação, e cruzar o que encontramos com os registros dos diferentes participantes do serviço. A afirmação do agente pode estar de acordo com o que uma ferramenta lhe informou e, ainda assim, não corresponder ao que aconteceu.

Quanto mais atores participam de um serviço, mais complexa se torna a verificação. E, à medida que delegamos decisões e ações aos agentes, aumenta a necessidade de precisão na descrição do comportamento que esperamos deles.

## O comportamento é a especificação

Uma das abordagens que venho desenvolvendo na pesquisa é o BDAD (*Behavior-Driven Agent Design*), uma proposta para especificar, implementar e avaliar o comportamento de agentes.

Parte da inspiração vem de duas práticas conhecidas da engenharia de software. O *Test-Driven Development* (TDD), popularizado por [Kent Beck](https://www.informit.com/store/test-driven-development-by-example-by-example-9780321146533), utiliza testes para orientar a implementação. No início dos anos 2000, [Dan North](https://dannorth.net/blog/introducing-bdd/) desenvolveu o *Behavior-Driven Development* (BDD) a partir de dificuldades que encontrava ao ensinar TDD. A mudança de vocabulário, dos testes para o comportamento esperado, ajudou a aproximar a discussão de requisitos das pessoas que conheciam o negócio.

Tenho investigado até onde podemos levar essa ideia quando desenhamos agentes. Um agente pode escolher ferramentas e percorrer caminhos diferentes para alcançar um mesmo objetivo. Algumas dessas escolhas podem variar; outras precisam respeitar condições que não podem ser violadas.

No exemplo do pagamento, o objetivo é cancelar uma transação específica. Um dos invariantes é que o agente não deve executar a operação enquanto houver ambiguidade sobre qual pagamento o cliente quer cancelar. Outro diz respeito à autorização. Também precisamos determinar quais evidências permitem ao agente afirmar que o cancelamento foi concluído.

Chamo de contrato comportamental (*agent behaviour contract*) o artefato que descreve uma situação, o comportamento esperado e as evidências necessárias para avaliar se esse comportamento foi preservado. O modelo e o prompt podem mudar sem que o contrato precise mudar junto.

O BDAD ainda é uma proposta metodológica em desenvolvimento, sem validação empírica. A discussão recente sobre verificabilidade oferece uma oportunidade de examinar algumas de suas premissas. Três acontecimentos das últimas semanas ajudam nesse exame.

## Uma empresa feita de pessoas e agentes

Em 12 de dezembro, Johnny Ho, cofundador da Perplexity, publicou uma [reflexão sobre a composição das empresas](https://x.com/randomjohnnyh/status/2131806596003205228):

> The company is the sum of the people and the agents.

Ho observa que, à medida que agentes participam da manutenção dos sistemas de uma empresa, podem acumular conhecimento sobre seu funcionamento. A pergunta que ele propõe é como delegar também a escolha do que fazer a seguir e permitir que esses agentes aperfeiçoem os próprios sistemas com segurança.

Para 2027, ele antevê maior automação do ciclo de engenharia, da correção de bugs à implantação. Por isso, escreve, prever resultados se torna mais crítico do que nunca, e as empresas vão precisar identificar artefatos aprovados por pessoas e verificados.[^1] Uma das respostas à publicação acrescenta a necessidade de verificar o que os agentes produzem.

[^1]: Artefato é o produto concreto de um trabalho, algo que pode ser examinado, aprovado ou modificado. Na publicação de Ho, são as coisas que os agentes produzem, como uma correção de código ou uma nova versão do sistema. Neste texto, a palavra também vale para documentos, como uma especificação ou um contrato comportamental.

Há uma diferença importante entre aprovar e verificar. Podemos aprovar um artefato sem ter verificado suas propriedades. Podemos também verificar suas propriedades sem ter decidido se o artefato deveria existir daquela forma.

## Verificação formal

A engenharia de software dispõe há décadas de técnicas para especificar e verificar propriedades de programas. Uma referência particularmente interessante para o BDAD é o *Design by Contract*, de Bertrand Meyer, que utiliza pré-condições, pós-condições e invariantes[^2] para estabelecer obrigações e garantias entre componentes de software.

[^2]: Pré-condição é o que precisa ser verdade antes de uma operação começar. Pós-condição é o que ela entrega ao terminar. Invariante é o que continua valendo antes e depois de cada operação.

Imagine que queremos estabelecer que uma função de cancelamento de pagamento não possa ser executada com sucesso sem a autorização requerida. Podemos escrever testes que exercitem diferentes situações. A verificação formal permite demonstrar matematicamente que uma propriedade é satisfeita em todas as execuções abrangidas por um modelo, dadas as suas premissas.

Uma demonstração desse tipo não substitui todos os testes. Tampouco estabelece que todas as obrigações relevantes foram contempladas na especificação. Seu valor está na garantia que oferece sobre propriedades precisamente delimitadas.

Um dos obstáculos práticos à adoção dessas técnicas é o trabalho necessário para formalizar propriedades e construir as provas. O que acontece se agentes puderem ajudar a realizar esse trabalho?

## Rattle e os limites da prova

Em 17 de dezembro, a Anthropic disponibilizou o [Rattle](https://github.com/anthropics/rattle), uma linguagem de programação experimental, semelhante a Rust, concebida para um cenário de desenvolvimento em que agentes escrevem parte substancial do software.

As funções podem conter contratos formais, cujas condições dão origem a obrigações de prova.[^3] Um assistente de provas,[^4] o AnTT, verifica essas demonstrações. A linguagem dispõe ainda de um backend[^5] verificado, que procura preservar as propriedades estabelecidas até o código executável.

[^3]: Uma obrigação de prova (*proof obligation*) é uma afirmação que precisa ser demonstrada para que o programa seja aceito. No exemplo da documentação do Rattle, a função que lê um item de uma lista só aceita índices menores que o tamanho da lista, e cada chamada precisa demonstrar que respeita esse limite.

[^4]: Em inglês, *proof assistant*. Programa que confere, passo a passo, se uma demonstração matemática está correta.

[^5]: A etapa final do compilador, que traduz o programa para código de máquina.

Compiladores verificados, como o CompCert, já existem. O interesse do Rattle está na combinação dessa tradição com a possibilidade de utilizar agentes na elaboração das implementações e das respectivas provas.

Ainda há componentes dos quais a verificação depende sem demonstrar sua correção, como a primeira tradução do código-fonte para o formato interno do compilador.[^6] O próprio AnTT ainda não foi verificado, e a documentação admite falhas conhecidas nele e na linguagem. O projeto também não passou por auditoria de segurança e não é recomendado para produção.

[^6]: A documentação chama esse formato de MIR e trata a tradução para ele como confiável, sem prova, porque a linguagem ainda não tem uma semântica formal definida.

No dia seguinte ao lançamento, um pesquisador de métodos formais abriu um [pull request intitulado No Thanks](https://github.com/anthropics/rattle/pull/27), propondo, em tom de brincadeira, a remoção de todo o projeto. Depois, numa edição da descrição do pedido, esclareceu que recebia com entusiasmo o interesse pela verificação formal, mas criticava o que considerava uma falta de diálogo com pesquisadores de teoria dos tipos e linguagens de programação. Alegou que pesquisadores cujas contribuições fundamentaram o trabalho não haviam sido consultados. A documentação da Anthropic reconhece influências acadêmicas, mas não pude confirmar de maneira independente a alegação sobre a consulta.

Outra discussão me chamou a atenção.

Em 19 de dezembro, o desenvolvedor Modestas Valauskas publicou [três problemas de sintaxe no parser formalmente verificado do Rattle](https://modulovalue.com/blog/bugs-in-a-verified-parser/).[^7] Em um dos casos, uma anotação antes de um caractere provocava a rejeição do código, enquanto a mesma anotação antes de um número era aceita. Os três casos foram reproduzidos por outro desenvolvedor, na discussão do Hacker News.

[^7]: Parser é o componente que lê o código-fonte e reconhece sua estrutura.

A implementação estava de acordo com a gramática formal, o conjunto de regras que define o que conta como código válido na linguagem. O problema apontado estava no fato de que a gramática aparentemente não correspondia à intenção de quem havia concebido a linguagem.

Na [discussão que se seguiu](https://news.ycombinator.com/item?id=50958822), Sujay Jayakar, um dos criadores do Rattle, reconheceu que representar a intenção do desenvolvedor em uma especificação formal continua sendo um problema de design em aberto.

É possível demonstrar que um programa satisfaz uma especificação que não descreve adequadamente o que queremos que ele faça.

## O que os pesquisadores da OpenAI sabem sobre as decisões de seus agentes?

Em 18 de dezembro, a OpenAI publicou uma [investigação sobre a supervisão humana](https://openai.com/index/human-oversight-of-ai-research/) (*human oversight*) na pesquisa realizada com agentes. O estudo examina a utilização interna do Codex. Os agentes já participam de decisões que podem modificar o que um experimento investiga e como seus resultados serão interpretados.

Entre abril e novembro de 2026, excluídos os fluxos massivamente automatizados, o número de decisões de desenho de pesquisa atribuídas ao Codex aumentou 16 vezes, enquanto o volume de utilização cresceu oito vezes.

Em outra parte da investigação, 94 pesquisadores responderam a 540 perguntas de múltipla escolha, com três alternativas cada, sobre decisões tomadas pelos seus agentes. Nas decisões que eles mesmos classificaram como de máxima importância, acertaram 51% das perguntas que tentaram responder. Um palpite ao acaso acertaria 33%. O relato final do Codex mencionava 60% dessas decisões, e as outras 40% ficaram de fora.

O estudo tem limitações: mede a compreensão retrospectiva de pesquisadores de uma única organização, não a qualidade de todas as decisões ou a eficácia de todos os mecanismos de supervisão. Seus resultados também não permitem atribuir causalmente à IA a perda de compreensão. A própria OpenAI relata situações nas quais agentes ajudam a reunir informações e melhorar a revisão humana.

Ainda assim, o estudo ajuda a localizar um problema. Uma pessoa pode continuar responsável por uma decisão sem conhecer algumas das escolhas que contribuíram para produzi-la.

Não basta preservar uma etapa de aprovação humana no processo. É preciso preservar as condições que permitem às pessoas exercer seu julgamento. O estudo não trata da verificação formal, mas oferece um exemplo de como a compreensão das decisões delegadas pode limitar a supervisão humana.

## Quem pode mudar a especificação?

A questão levantada por Johnny Ho ganha outra dimensão quando examinamos o Rattle e o estudo da OpenAI.

Voltemos ao pagamento agendado. O agente pode receber autorização para cancelar uma operação. Um agente de engenharia pode receber autorização para modificar a implementação do serviço, desde que preserve determinados contratos. Uma terceira possibilidade é conceder a um agente a autoridade para mudar os próprios contratos.

São delegações diferentes.

A mudança de uma implementação pode ser verificada contra uma especificação existente. A mudança da especificação altera potencialmente os critérios usados nessa verificação. Se uma regra de negócio estabelece que uma transação exige a autorização de duas pessoas, remover essa exigência não é uma simples decisão de implementação, ainda que o novo código satisfaça perfeitamente o contrato atualizado.

A autoridade para modificar a implementação precisa ser distinguida da autoridade para modificar a especificação que a governa. Numa das [respostas à publicação de Ho](https://www.teapawt.org/randomjohnnyh/status/2131806596003205228), um participante identificado como Alain chega perto dessa ideia: quando agentes passam a aperfeiçoar os próprios sistemas, a aprovação deveria recair sobre as regras que eles não podem quebrar, e não sobre os resultados.

Essa distinção ajuda a organizar quatro atividades que, no desenvolvimento de serviços com agentes, tendem a se confundir:

| Atividade | Pergunta |
| --- | --- |
| Validação | A especificação representa adequadamente o comportamento pretendido? |
| Autorização | Quem tem legitimidade para aprovar a ação ou mudar a especificação? |
| Verificação | A implementação ou execução respeita as propriedades estabelecidas? |
| Monitoramento e confirmação operacional | O que aconteceu no serviço, e quais evidências permitem examinar o resultado? |

A separação entre verificar e validar (*verification and validation*, ou V&V) é antiga na engenharia de sistemas, e o [manual de engenharia de software da NASA](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695440/SWE-055%2B-%2BRequirements%2BValidation) trata a validação de requisitos como atividade própria.

Um contrato comportamental precisa estabelecer como sua preservação poderá ser examinada. Isso não significa que todos os aspectos de um agente devam ser formalmente provados. Algumas propriedades poderão ser verificadas por métodos formais; outras dependerão de avaliações comportamentais e de registros de execução, conferidos contra os sistemas responsáveis pelo estado do serviço. Há questões que só o acompanhamento contínuo da operação poderá revelar.

## Da verificabilidade do agente à verificabilidade do serviço

Voltemos novamente ao banco. Suponha que o agente tenha identificado o pagamento correto, respeitado a autorização do cliente e solicitado o cancelamento. O sistema que executa a operação pode, entretanto, registrar um pedido ainda pendente. Se o serviço não dispõe de uma maneira confiável de distinguir um pedido recebido de um cancelamento concluído, verificar o comportamento do agente não resolverá o problema inteiro.

A verificabilidade envolve também a qualidade e a origem das informações utilizadas, as regras que orientam decisões humanas e automatizadas, a validade das autorizações, a integridade dos registros e a possibilidade de contestar ou revisar uma decisão. São propriedades que dependem do modo como a organização desenha e opera seus serviços, mesmo quando nenhuma IA participa de uma determinada etapa.

Isso não exige que todas as pessoas tenham acesso a toda a informação. O cliente, o atendimento e a auditoria podem ter necessidades distintas. O importante é que cada um disponha de evidências adequadas à sua responsabilidade e que essas evidências sejam coerentes entre si.

O BDAD trata de uma parte desse problema: a especificação e a avaliação do comportamento esperado dos agentes. A verificabilidade que venho discutindo no livro tem um alcance mais amplo. Ela diz respeito às afirmações, decisões e ações de um serviço e às condições que a organização oferece para que possam ser examinadas.

## O trabalho de estabelecer o comportamento

Vejo uma conexão entre duas das qualidades que venho discutindo no livro: verificabilidade e compreensibilidade.

Para que uma especificação seja um artefato compartilhado entre disciplinas, ela precisa ser compreensível para as pessoas que têm conhecimento e autoridade para validá-la, e suficientemente precisa para que sua implementação e execução possam ser verificadas.

Especialistas de produto, profissionais de atendimento, engenheiros, designers e pessoas responsáveis pelo risco conhecem partes distintas de um serviço. É desse conhecimento distribuído que vêm muitas das condições que precisam ser preservadas quando o serviço é automatizado.

A especificação do comportamento de um agente exige compreender o domínio, as necessidades das pessoas, os limites da delegação e as responsabilidades da organização. Uma questão que tenho explorado no BDAD é como transformar esse trabalho em uma prática de elicitação comportamental, anterior à escolha da implementação.

Se engenheiros passarem a dedicar mais tempo a prever e verificar as ações de agentes, como sugere a conversa em torno da publicação de Ho, quem vai estabelecer o que conta como comportamento aceitável?

A pergunta tem duas metades. Uma é de conhecimento: reunir o que produto, atendimento, engenharia e risco sabem sobre o serviço. A outra é de legitimidade: decidir quem pode aprovar e mudar o contrato.

Suspeito que a primeira se tornará uma das responsabilidades mais importantes do design de produto nas organizações agênticas.

---

## Referências

- Kent Beck. [*Test-Driven Development: By Example*](https://www.informit.com/store/test-driven-development-by-example-by-example-9780321146533), 2002.
- Dan North. [Introducing BDD](https://dannorth.net/blog/introducing-bdd/), 2006.
- Eiffel Software. [Design by Contract and Assertions](https://www.eiffel.org/doc/eiffel/Design_by_Contract_and_Assertions).
- [CompCert — compilador C formalmente verificado](https://compcert.org/).
- Johnny Ho. [Publicação original no X](https://x.com/randomjohnnyh/status/2131806596003205228), 12 de dezembro de 2026 ([espelho público da publicação e das respostas](https://www.teapawt.org/randomjohnnyh/status/2131806596003205228)).
- Anthropic. [Rattle](https://github.com/anthropics/rattle), [AnTT](https://github.com/anthropics/rattle/tree/main/antt) e [Threat Model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md), dezembro de 2026.
- OfficeChai. [Anthropic Releases Rattle, A Rust-Like Language Built To Prove AI-Written Code Is Correct](https://officechai.com/ai/anthropic-releases-rattle-a-rust-like-language-built-to-prove-ai-written-code-is-correct/), dezembro de 2026 (data de publicação do repositório).
- [No Thanks — pull request #27](https://github.com/anthropics/rattle/pull/27), 18 de dezembro de 2026.
- OpenAI. [Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research/), 18 de dezembro de 2026.
- Modestas Valauskas. [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/), 19 de dezembro de 2026.
- [Discussão no Hacker News](https://news.ycombinator.com/item?id=50958822), dezembro de 2026.
- NASA. [Software Engineering Handbook: Requirements Validation](https://swehb.nasa.gov/spaces/SWEHBVD/pages/102695440/SWE-055%2B-%2BRequirements%2BValidation).
