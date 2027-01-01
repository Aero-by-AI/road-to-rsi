# O caminho até o RSI

**Josué Iñaki Pico (Aero-by-AI)** · situação em 1 de janeiro de 2027

[English](README.md) · **Português** · [中文](README.zh.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [العربية](README.ar.md) · [Hrvatski](README.hr.md) · [Български](README.bg.md) · [Italiano](README.it.md) · [Deutsch](README.de.md)

Uma IA só melhorou a si mesma de verdade quando a versão que ela criou consegue fazer uma próxima mudança melhor do que a original faria, com a mesma falha para consertar e o mesmo número de tentativas.

Essa é a linha de chegada que uso para o autoaperfeiçoamento recursivo (RSI). Os meus modelos ainda não a cruzaram. Esta página é o caminho até aqui: o que estudei, o que faltava, o que montei, o que medi e o que deu errado.

Para mim, RSI são duas coisas juntas: **um conjunto de ferramentas que a IA consiga usar de verdade e um conjunto de regras bem definidas para o processo de melhorar.** Quando fui procurar, não achei esse conjunto de ferramentas, então comecei a construir.

[Sobre o método: experimentação exploratória](#about-the-method) · [O que faltava](#o-que-faltava) · [O debugger](#o-debugger) · [A trajetória](#a-trajetória) · [Os números](#os-números) · [Erros que viraram regra](#erros-que-viraram-regra) · [As 11 regras](#as-11-regras) · [O que estudei](#o-que-estudei) · [Hoje](#hoje)

<a id="about-the-method"></a>

## Sobre o método: experimentação exploratória

Os estudos e testes deste repositório são feitos por *experimentação exploratória*: partem de um conceito inicial, não da teoria pronta, e seguem o que os experimentos mostram. Não dá para chegar a um lugar completamente novo com um manual que já diz como é o caminho e como ele funciona.

Por isso você vai encontrar nomes fantasiosos e analogias no meio de partes científicas, às vezes para coisas que já têm nome técnico. Aqui, por exemplo, um *circuito de memória* é uma pequena mudança nos pesos que guarda uma conversa. O nome mostra como a ideia foi explorada. O que sustenta cada resultado são as medidas, os controles e os limites escritos junto dele.

## O que faltava

Uma IA que trabalha em si mesma precisa dar voltas num ciclo: achar uma falha, olhar por dentro, mudar algo, medir, desfazer ou guardar, lembrar, começar de novo. Cada passo pede uma ferramenta.

| Para melhorar, a IA precisa | O que encontrei | O que montei | Em que pé está |
|---|---|---|---|
| **Ver a si mesma trabalhando** | Boas bibliotecas de pesquisa, para um modelo que elas mesmas carregam | Rastros camada por camada no [live-weights](https://github.com/Aero-by-AI/live-weights), e no [Demiurge](https://github.com/Aero-by-AI/demiurge) um rastro da resposta que aponta as peças por trás de uma palavra | Funciona no modelo inteiro de 35B |
| **Mudar a si mesma sem reiniciar** | Editar o arquivo, converter, quantizar, carregar tudo de novo | Edição dos pesos na memória da placa, com o modelo rodando | Funciona, e toda mudança pode ser desfeita |
| **Parar no meio de um pensamento** | Debuggers que rodam o modelo dentro deles mesmos | Um debugger que se conecta a um motor que já está rodando (o Gufo, compilado com o meu remendo) | Parar e seguir funciona no modelo inteiro: 300 de 300 respostas iguais. Mudar o estado parado foi provado numa cópia cortada em 4 camadas |
| **Saber se melhorou** | É fácil deixar o modelo dar nota a si mesmo | Um juiz em código puro, perguntas lacradas e controles aleatórios | Funciona, e até agora não aprovou nenhuma melhora |
| **Lembrar o que já tentou** | Um contexto que enche e se desgasta | Circuitos de memória, e um caderno que passa de uma rodada para a outra | Os circuitos passaram em testes curtos, e o trabalho longo está em teste agora. O caderno entre rodadas está pronto, mas ainda não foi usado com o modelo de verdade |
| **Seguir um processo** | Receitas soltas | 16 regras para o menor ajuste, 11 regras para o RSI | O Qwen4 já se editou com as 16. As 11 não estão provadas como conjunto |

## O debugger

Imagine que a IA tem uma ideia sobre os próprios pesos. No jeito comum, ela muda um arquivo, converte, carrega uns 49 GB de novo e só então descobre que a ideia era ruim. Aí começa tudo outra vez para a próxima ideia.

Com um debugger que trabalha em tempo real, a ideia entra no modelo que está rodando, a pergunta é feita na hora e a mudança sai. A IA pode errar muitas vezes seguidas com o mesmo modelo carregado, e ninguém precisa encostar na máquina. Por isso considero esta uma das ferramentas mais importantes para o autoaperfeiçoamento real e completamente autônomo: **ela deixa a IA trabalhar no modelo que está rodando, no momento em que ele roda.**

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/editor-qwen4.jpg" alt="O painel do live-weights com o editor de pesos aberto no Qwen4" width="100%"></p>

São três injeções em tempo real, cada uma num lugar:

1. **Nos pesos.** Um programa separado acha os tensores na memória da placa (648 dos 882 do Qwen4) e escreve neles com o modelo carregado. O arquivo no disco fica como estava, e restaurar devolve os bytes originais.
2. **No pensamento.** O modelo para depois de uma camada, no meio de uma palavra. Dá para ler e mudar o estado. Depois ele anda uma camada, ou segue com a mesma conta.
3. **Na memória.** Uma conversa vira uma pequena mudança nos pesos. Ela entra, 32 símbolos fixos passam uma vez pelo modelo, e ela sai. O modelo lembra da conversa sem ter o texto no contexto.

A [tabela do live-weights](https://github.com/Aero-by-AI/live-weights#readme) compara o debugger com os outros que li, por três critérios: segurar a conta no meio de uma palavra, mudar o estado parado e trabalhar num motor separado que já está rodando.

## A trajetória

**27 a 29 de novembro. Começou pelo estrago.** Eu queria saber o que a compressão quebra num modelo, de um único peso até a resposta. Esperava achar o lugar do dano. Ele não tem lugar: está espalhado por tudo. O que aparece é a dúvida. Num conjunto de contas, conferir os 20% de respostas em que o modelo original tinha menos certeza pegou 78% dos erros. Nas versões comprimidas, pegou de 39% a 68%.†

**11 de dezembro. Pequeno e barato.** Não consigo disputar com empresas que rodam testes de milhões. Decidi que dez bons testes de 10 minutos valem mais do que um só de uma hora. Num modelo pequeno, 3 matrizes entre 196 recuperaram 18,7% do que a compressão tinha tirado. Três sorteadas recuperaram 2,7%.

**20 de dezembro. O modelo acordado.** Eu me perguntei por que os pesos tinham de ser editados num arquivo se já estavam na memória. Naquele dia a primeira mudança foi escrita num modelo carregado. A resposta mudou, eu restaurei, e a resposta original voltou idêntica.† O live-weights ficou público no dia seguinte.

**21 e 22 de dezembro. A busca cega.** No dia 21, com o juiz pronto, foram 102 ensaios, pulando camadas ou simplificando matrizes, e nenhum foi aprovado.† No dia 22 procurei a "área da matemática" e desliguei 45 especialistas que pareciam ser ela. As contas difíceis seguiram em 24 de 24.† Uma habilidade não mora onde ela acende.

**24 de dezembro. O Pulse.** O modelo inventava coisas sobre um fato que conhecia.† Em vez de procurar às cegas, escrevi a resposta certa e segui os dois caminhos, o certo e o dele. No começo a busca partia da camada em que eles ficavam mais longe um do outro, e num caso novo isso falhou na mesma noite. Desde então ela varre o modelo inteiro, parte de onde um toque ajuda mais, anda para os dois lados e procura a menor mudança que traz a resposta de volta. No mesmo dia tirei "AGI" dos objetivos e fiquei com o RSI, com a linha de chegada do topo desta página.

**25 de dezembro. O modelo editou a si mesmo.** Também troquei de modelo: o anterior já tinha sido alterado antes de chegar a mim e podia contaminar os resultados. O Qwen4 recebeu 15 regras e as ferramentas. A primeira edição que ele aprovou caiu na minha conferência, porque mudanças sorteadas faziam o mesmo em 6 de 10 sorteios. Consertei as regras, que viraram 16, e ele tentou de novo. Escolheu a pergunta, escreveu a resposta-alvo, varreu as 40 camadas em faixas de quatro e mudou quatro delas. Essa edição ganhou dos controles.

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/self-edit-qwen4.png" alt="O Qwen4 editou quatro das próprias camadas enquanto rodava. Antes, não dá o número de mortos da Grande Fome Chinesa. Depois, dá" width="100%"></p>

Ela também mostrou o limite. Com o raciocínio ligado, o modelo original já sabia a resposta. A edição não ensinou nada novo: só deixou o modelo dizer, sem pensar, o que já sabia. E, de 12 outras perguntas sobre assuntos censurados, duas pioraram.

**26 de dezembro. O vazamento.** Uma rodada inteira se perdeu e o modelo recusou todos os pedidos por cerca de três horas. Culpei a força das edições. A causa era a própria escrita, que passava do fim de um bloco da memória da placa e estragava o tensor guardado logo depois. Depois de entender, deu para prever qual vizinho seria atingido: 146 de 146.

**27 de dezembro. Insistir.** A máquina caiu no meio de um teste, antes do primeiro número útil. Repeti com pausas e ele terminou. Naquela noite comecei o Demiurge, um laboratório que roda o modelo de 35B a partir do disco com cada cabeça e cada especialista ao alcance. Depois veio o Pulse Core, uma linguagem para escrever circuitos que entram no modelo e saem dele. Os dois ficaram públicos no dia 29.

**28 de dezembro. Uma cópia trabalhando na outra.** Uma cópia do Qwen4 recebeu ferramentas para consertar outra. Achou uma falha real: escrever de trás para frente palavras de seis letras ou mais. Tentou cinco mudanças e não consertou nada. Também errava o gabarito nos mesmos assuntos da cópia que examinava. A verdade tem de vir de fora.

**29 de dezembro. Memória sem texto.** A conversa transformada em circuito respondeu 9 de 9 perguntas. Outra versão, ligada o tempo todo, acertou 4. Ele funciona melhor quando dispara uma vez e vai embora.

**31 de dezembro. As peças juntas.** Está em [Hoje](#hoje).

† Medido no Qwen3.8-Flash-Next, o modelo anterior. Todo o resto aqui é Qwen4-35B-A3B, menos o de 11 de dezembro, que é Qwen2.5-1.5B.

## Os números

Um número diz pouco sem outro ao lado, então cada resultado vem com o controle.

| Pergunta | Resultado | Controle | Veredito |
|---|---|---|---|
| Edição às cegas melhora o modelo?† | 0 de 102 ensaios aprovados. O melhor foi de 269 para 285 em 512 nos tipos de pergunta conhecidos | A mesma edição em tipos novos: de 297 para 296 em 384 | Falhou |
| O modelo consegue escolher a própria edição? | Dá o número em 6 de 12 formas da pergunta | Original 0 de 12, sorteadas 3 de 60, direções de outros assuntos 2 de 120 | Passou, num caso |
| Essa edição estragou a matemática dele? | 130 de 134 problemas difíceis | Original 130, sorteadas 128, 129 e 131 | Sem perda visível, mas a prova está perto do teto |
| Importa quais neurônios são mudados? | 24 de 30 assuntos contados, girando 0,09% dos neurônios das camadas 8 a 36 | Neurônios sorteados: 4, 0 e 1 | Sim, mas o critério completo não foi cumprido: também inventou ou negou em 10 respostas, contra 3 do original |
| Dá para mudar um comportamento sem tocar no resto? | Uma recusa virou aceite em 19 de 30 frases, contra 7 antes | A palavra seguinte mudou em 108 de 300 textos sem relação | Falhou: vaza |
| Dá para achar as peças que decidiram uma palavra? | As 8 peças achadas pesaram mais que 8 sorteadas em 24 de 24 textos | Tirá-las trocou a palavra em 11 de 24 textos, as sorteadas em 2 de 120 sorteios | Passou |
| Quem traz de volta o começo da conversa? | 16 de 160 cabeças de atenção sobem os tokens de fatos certos de 42,1% para 85,5% | Melhor de 3 grupos sorteados: 66,9% | Passou lendo. Escrevendo, 15 de 36 |
| Um empurrão de "curiosidade" resolve mais problemas? | 35 de 40 | Sem empurrão 37, empurrão sorteado 39 | Falhou |
| Uma conversa pode virar uma mudança nos pesos? | 9 de 9, com 32 posições no lugar de 117 a 139 | Nada 0 de 9. Circuito de outra conversa 0 de 9 na leitura, 1 na nota automática | Passou, em conversas curtas |
| O Demiurge faz as mesmas contas que a referência? | 63.326.236 valores, 0 diferentes | A referência é o código de processador do Gufo | Passou, em 24 tokens |

Detalhes, limites e os outros estudos: [achados técnicos](https://github.com/Aero-by-AI/live-weights/tree/main/findings) e [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed).

## Erros que viraram regra

- **"0 de 3 ao acaso" me enganou.** A mesma pergunta depois deu 6 de 10. Três sorteios não provam nada, e agora são pelo menos 10.†
- **O acaso pode ser um adversário fraco.** Uma direção sorteada mexia no texto comum 3,4 vezes menos que uma real. O controle forte é uma direção real de outro assunto.
- **A chance subiu e a resposta estava errada.** Num caso a busca disse "certo" para uma resposta que negava o fato. Agora a resposta inteira é lida.†
- **Testei só sem raciocínio.** Pensando, o modelo já sabia. Uma falha só conta se aparecer dos dois jeitos.
- **A régua também treme.** Mudar o último bit ou os dois últimos numa linha de uma camada já muda a palavra seguinte em cerca de 35 de 300 textos. Todo efeito agora é comparado com isso.
- **Conta não mede tudo.** Embaralhar uma matriz inteira na camada 10 ou na 21 derrubou menos de 4 de 64 somas. Quando troquei para textos comuns, com uma matriz da camada 5, o estrago estava em histórias, sentimentos e diálogos, e quase nenhum em fatos e código.
- **Consertar o caso e estragar o vizinho não é consertar.** Os vizinhos agora são escolhidos antes da edição.

## As 11 regras

O processo que qualquer IA segue aqui, seja quem for que conduza:

1. Ache uma falha de verdade, repetida em vários jeitos de perguntar e com o raciocínio ligado.
2. Confira a verdade fora do modelo, em duas fontes.
3. Só ajuste o que o modelo já sabe.
4. Antes de mexer, escreva a resposta certa, o que faria desistir e o que não pode piorar.
5. Uma mudança por vez, a menor que resolve.
6. Filtre com 10 edições sorteadas de mesmo empurrão. Só aprove se ganhar de todas as 20k − 1, k = edições tentadas.
7. Decida lendo as respostas de perguntas que não entraram na busca.
8. Quem edita não vê, não muda e não julga a prova final.
9. Volte sempre ao estado aprovado, e confira que voltou.
10. Guarde tudo, a falha também. A próxima volta começa lendo isso.
11. Só chame de RSI se o modelo novo editar uma cópia do mesmo aluno melhor que o original.

As regras 3 a 7 saíram das minhas próprias medidas. As outras ainda são candidatas, e a regra 1 é metade de cada.

## O que estudei

**Modelos que mudam a si mesmos.** Não sou o primeiro a fazer um modelo se editar. Estes são os trabalhos com que comparo o meu:
- [STaR](https://arxiv.org/abs/2203.14465) (2022): o modelo aprende com o próprio raciocínio quando a resposta pode ser conferida.
- [SEAL, Self-Adapting Language Models](https://arxiv.org/abs/2506.10943) (2025): o modelo escreve os próprios dados de treino.
- [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) (16 de novembro de 2026): o modelo parte do diagnóstico da própria falha.
- [Recursive Self-Editing](https://arxiv.org/abs/2611.29513) (22 de novembro de 2026): cinco gerações de edições escritas pelo modelo.
- [Self-Improvement Memory](https://arxiv.org/abs/2611.18856) (13 de novembro de 2026): guardar cada tentativa, inclusive as que falharam. O meu caderno entre rodadas adapta essa ideia, e ainda não está provado.

**Onde o conhecimento mora e como editá-lo:**
- [ROME](https://arxiv.org/abs/2202.05262) e [MEMIT](https://arxiv.org/abs/2210.07229): editar fatos, e testar os vizinhos além do alvo.
- [Refusal Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717): a base da edição que o Pulse usa.
- [LASER](https://arxiv.org/abs/2312.13558): reduzir o posto de uma única camada.
- [MeZO](https://arxiv.org/abs/2305.17333): ajustar por tentativa, sem retropropagação.
- [Tuned Lens](https://arxiv.org/abs/2303.08112): ler o que cada camada já sabe.

**Memória:** [Attention Matching](https://arxiv.org/abs/2602.16284), [Latent Context Compilation](https://arxiv.org/abs/2602.21221), [Self-Keyed In-Parameter Memorization](https://arxiv.org/abs/2610.36948) e [Retrieval Head](https://arxiv.org/abs/2404.15574).

**Projetos em que isto se apoia ou com que aprendi:** [Gufo](https://github.com/gufo-org/gufo), [llama.cpp](https://github.com/ggml-org/llama.cpp), [Project Maya](https://github.com/mw00/project-maya), [Heretic](https://github.com/p-e-w/heretic), [weights-lab](https://github.com/oumi-ai/weights-lab), [RogueLM](https://github.com/italianconcerto/roguelm), [Calmer](https://huggingface.co/Xananthium/Calmer-Qwen3.8-Flash-Next) e os modelos abertos da equipe Qwen.

## Hoje

As ferramentas existem uma a uma. O que estou montando agora junta todas num ciclo só, com uma IA e um juiz feito de código:

- A IA recebe um objetivo pequeno e dá um passo por vez.
- Em cada passo ela escolhe uma mudança numa peça do modelo. O programa aplica, faz as perguntas, compara as respostas com as certas e desfaz.
- Seis regras minúsculas entram como circuitos, cada uma na sua hora: começo, cada passo, desvio, acerto, erro e objetivo cumprido.
- O contexto é limpo a cada passo. Fica uma nota curta, e os assuntos que não são usados vão se apagando.
- A mesma IA também roda com tudo isso desligado. Esse é o controle.

A primeira rodada terminou em 31 de dezembro, com três objetivos pequenos e uma única rodada de cada lado. Com o ciclo ligado, a IA fechou 2 dos 3 objetivos; o controle fechou 1. Nas perguntas que ela nunca tinha visto, o ciclo não ganhou nada sobre o controle: 0 certas contra 1, de 6, no primeiro objetivo, e o mesmo dos dois lados nos outros dois (4 de 8 e 5 de 8). No terceiro objetivo, o controle gastou os 12 passos escrevendo mudanças que o programa recusa, e o aviso não dizia por quê, então parte da diferença pode vir daí. Esse ciclo ainda não é público.

O que continua em aberto:

- Nenhuma edição melhorou o modelo e também passou nas perguntas lacradas.
- Não sei como consertar uma resposta sem vazar para outras.
- A memória por circuito não foi provada em conversas longas.
- Ainda não consegui testar se um modelo meu, melhorado, faria a próxima edição melhor do que o original. Essa é a pergunta que decide tudo.

## As ferramentas

| | |
|---|---|
| [live-weights](https://github.com/Aero-by-AI/live-weights) | Editar, depurar e medir um modelo enquanto ele roda |
| [Demiurge](https://github.com/Aero-by-AI/demiurge) | Um laboratório para o interior de um modelo: rastrear, desligar, injetar |
| [Pulse Core](https://github.com/Aero-by-AI/pulse-core) | A linguagem dos circuitos que entram e saem |
| [weights-mcp](https://github.com/Aero-by-AI/weights-mcp) | Deixa uma IA ler e comparar pesos sozinha |
| [agent-sandbox](https://github.com/Aero-by-AI/agent-sandbox) | Uma caixa fechada onde o modelo trabalha nos próprios pesos |
| [eval-mutation](https://github.com/Aero-by-AI/eval-mutation) | Quebra o modelo de propósito para ver se a prova percebe |
| [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed) | O mapa do modelo: cada tensor, cada equação |

O registro da edição que o Qwen4 fez em si mesmo, com a tentativa que falhou, está em [`examples/self-edit`](https://github.com/Aero-by-AI/live-weights/tree/main/examples/self-edit).
