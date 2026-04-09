# Atividade 01 — Orientações para a Fase de Coleta
### De: Lu | Para: ApexSoftware

---

## Olá, pessoal!

Meu nome é Lu — sou monitora da disciplina e trabalho diretamente com o professor. Ao longo dessa atividade, meu papel não é dar as respostas, mas ajudá-los a fazer as perguntas certas e a pensar com rigor sobre o que estão descobrindo.

Vou aparecer em três momentos: antes de vocês enviarem o questionário (agora), depois de receberem as respostas, e antes da apresentação final. Em cada momento, vou olhar para onde vocês estão e provocar o próximo passo. Contem comigo — mas não esperem que eu entregue o gabarito. Isso é trabalho de vocês. 😄

---

## O Estudo de Caso

Vocês estão levantando os requisitos para um novo sistema de gestão de biblioteca da **Faculdade Integrada Primavera (FIP)**, uma instituição privada de ensino superior localizada em Apucarana/PR. Fundada em 2003, a FIP tem cerca de **1.800 alunos ativos** distribuídos em 12 cursos de graduação nas áreas de tecnologia, saúde e gestão.

A **Biblioteca Central FIP** atende alunos, professores, funcionários e a direção da instituição. A equipe da biblioteca é composta por uma bibliotecária responsável e dois atendentes. A biblioteca realiza diariamente operações de atendimento — empréstimos, devoluções, reservas — e a direção aprovou em **março de 2026** um investimento para substituição do sistema atual por uma solução mais moderna. A motivação é que o sistema atual apresenta problemas que impactam o funcionamento da biblioteca e a experiência dos usuários.

**Missão de vocês:** levantar os requisitos do novo sistema com base nas informações obtidas junto aos stakeholders.

---

## As Pessoas que Participaram da Entrevista

Vocês enviaram seu questionário para três pessoas da equipe da biblioteca. Antes de ler as respostas, é essencial entender **quem é cada uma** — porque o que cada pessoa sabe, e como sabe, influencia diretamente o que ela diz.

### Júlia — Estagiária
- **Cargo:** Estagiária de biblioteca
- **Tempo na FIP:** 6 meses
- **Função no dia a dia:** Atendimento no balcão — registra empréstimos, devoluções e multas, anota reservas no caderno físico, realiza cadastros de usuários
- **Contexto:** Aprendeu o trabalho na prática, nos primeiros meses. Tem visão operacional e detalhada dos processos que executa cotidianamente. Sua referência é o sistema atual (BiblioFIP). **Disponibilidade: alta.**

### Rosa — Atendente Sênior
- **Cargo:** Atendente sênior
- **Tempo na FIP:** 10 anos
- **Função no dia a dia:** Organização do acervo físico, reposição de prateleiras, atendimento a dúvidas internas da equipe. Delegou boa parte do atendimento de balcão para a Júlia.
- **Contexto:** Conhece a biblioteca em profundidade — participou da criação de vários processos ao longo dos anos. Porém, como afastou-se do atendimento direto, alguns detalhes operacionais ficaram menos presentes na memória. Seu conhecimento é mais sólido em **regras de negócio** do que em sequências de tela. **Disponibilidade: média.**

### Ana — Bibliotecária Chefe
- **Cargo:** Bibliotecária responsável
- **Tempo na FIP:** 22 anos
- **Função no dia a dia:** Gestão geral da biblioteca — acervo, relatórios, decisões sobre regras, negociações, atendimento à direção. Tudo que é complexo ou estratégico chega até ela.
- **Contexto:** É a maior autoridade técnica e institucional sobre como a biblioteca funciona. Conhece cada regra, cada exceção, cada política. Porém, devido à alta demanda, suas respostas tendem a ser muito diretas e concisas — ela diz o essencial e não elabora além do que foi perguntado. **Disponibilidade: baixa.**

> ⚠️ **Atenção:** Três pessoas, três perspectivas, três níveis de experiência. Não trate todas as respostas como igualmente confiáveis em todos os temas. Uma resposta da Júlia sobre o fluxo de empréstimo pode ser mais detalhada do que a da Ana — mas sobre políticas e exceções, a hierarquia se inverte. Leia cada resposta considerando **quem está falando, há quanto tempo está na instituição e qual é sua função**.

---

## Cuidados na Interpretação das Respostas

Vocês recebem agora as três respostas. Antes de partir para a extração de requisitos, atenção a alguns pontos:

**As personas respondem de formas diferentes.** Júlia tende a dar respostas detalhadas e entusiastas sobre o que faz todo dia. Rosa responde de forma mais sucinta, em texto corrido, sem necessariamente seguir a ordem das suas perguntas. Ana é telegráfica — escreve o mínimo suficiente para responder. Adapte-se a cada estilo.

**Respostas incompletas não são erros — são oportunidades.** Se uma persona não cobriu um ponto importante, isso é informação: ou ela não sabe, ou não achou relevante mencionar. Ambos os casos pedem uma consulta mais específica nas próximas rodadas.

**O que não foi dito pode ser tão importante quanto o que foi dito.** Preste atenção nas ausências — temas que nenhuma das três abordou merecem atenção nas próximas consultas.

---

## Técnicas para Levantamento e Gestão de Requisitos

### Triangulação de Fontes

A triangulação consiste em corroborar uma informação obtida de uma fonte com informações de outras fontes independentes — entrevistas, documentos, observações. Wiegers & Beatty (2013) destacam que requisitos levantados de uma única fonte estão sujeitos a distorções, lacunas e vieses do entrevistado. Quando duas ou três fontes independentes confirmam a mesma informação, a confiança no requisito aumenta substancialmente.

**Como aplicar:** para cada regra de negócio levantada, identifique se ela foi confirmada por mais de uma persona ou por um documento. Se veio de uma única fonte, marque como "a confirmar".

> WIEGERS, K.; BEATTY, J. *Software Requirements*. 3. ed. Microsoft Press, 2013. cap. 7.

### Gestão de Contradições entre Stakeholders

Conflitos entre stakeholders são esperados e normais em levantamentos reais. Sommerville (2011) afirma que "diferentes stakeholders têm diferentes prioridades e pontos de vista, e é comum que suas descrições do sistema se contradigam". O problema não é a contradição em si — é deixá-la passar despercebida ou adotar uma versão sem análise.

**Protocolo para contradições:**
1. Registre ambas as versões no documento de requisitos
2. Identifique a autoridade de cada fonte sobre o tema específico
3. Verifique se existe documentação escrita que desfaz o empate
4. Se persistir, escale para a fonte com maior autoridade sobre o assunto
5. Documente a decisão tomada e a justificativa

> SOMMERVILLE, I. *Software Engineering*. 10. ed. Pearson, 2011. cap. 4.

### Rastreabilidade de Requisitos

Rastreabilidade é a capacidade de associar cada requisito à sua origem: qual stakeholder afirmou, em qual momento, com qual evidência de suporte. Segundo o SWEBOK (IEEE, 2014), a rastreabilidade é um atributo essencial de qualidade de um documento de requisitos — permite auditar, revisar e justificar cada decisão tomada.

**Como aplicar:** ao registrar um requisito, anote sempre a fonte — "confirmado por Ana", "mencionado por Júlia, a confirmar com Rosa", "consta no Manual de Atendimento (Rosa, seção 5)".

> IEEE Computer Society. *SWEBOK Guide v3.0 — Software Engineering Body of Knowledge*. IEEE, 2014. cap. 1.

### Análise Contextual do Entrevistado

Pressman & Maxim (2020) alertam que o contexto do entrevistado — seu papel, sua experiência, sua proximidade com o processo — influencia diretamente a qualidade das informações obtidas. Um operacional descreve o fluxo com precisão, mas pode desconhecer exceções e políticas. Um gestor conhece as políticas, mas pode não lembrar dos detalhes de execução.

**Como aplicar:** antes de confiar em uma resposta, pergunte: *"essa pessoa tem condições de saber isso com precisão, dado o seu cargo e suas funções?"*

> PRESSMAN, R. S.; MAXIM, B. *Software Engineering: A Practitioner's Approach*. 9. ed. McGraw-Hill, 2020. cap. 5.

---

## Avaliação do Questionário — ApexSoftware

### Pontos Fortes
- Questionário organizado em seções temáticas, com identificação de persona em algumas seções — demonstra início de pensamento estratégico
- Cobre os processos centrais: empréstimo, devolução, multas, reservas e relatórios
- A pergunta 14 (tipos de usuários com regras diferentes) é um excelente ponto de partida para explorar regras de negócio específicas

### Onde a Equipe Está Agora
Vocês montaram um questionário consistente para levantar o funcionamento básico do sistema. A equipe está em um ponto **organizado e promissor**, mas ainda com pouca precisão nas regras que diferenciam um levantamento mediano de um levantamento forte. O básico foi bem coberto; agora o ganho está em aprofundar.

### O que Melhorar nas Próximas Consultas
- Quando a pergunta tocar em prazo, limite ou penalidade, evitem o singular genérico e desdobrem por perfil: aluno, professor, funcionário e direção
- Vocês perguntaram se há diferenças entre tipos de usuário; o próximo passo é transformar isso em perguntas fechadas e específicas
- Nenhum documento foi solicitado nesta fase. Isso enfraquece a triangulação. Avaliem se vale usar uma consulta para pedir material de apoio
- Olhem para o acervo com mais desconfiança analítica: todos os materiais seguem exatamente as mesmas regras de empréstimo?

### Reafirmação
Vocês começaram bem. Há método, há cobertura e há perguntas que mostram leitura correta do problema. Se a equipe sair do nível genérico e passar a buscar diferenças concretas entre perfis, bloqueios e tipos de material, tem boas chances de evoluir bastante nas próximas fases.

### Encaminhamento para a Atividade 02
A próxima fase deve ser construída com participação real da equipe e com aproximação do professor. O objetivo não é apenas entregar um refinamento melhor escrito, mas mostrar evolução concreta de leitura, interpretação e decisão. Não usem IA para pensar no lugar de vocês. O professor precisa conseguir enxergar o quanto a equipe amadureceu entre uma atividade e outra.
