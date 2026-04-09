# Minhas Anotações — Processos da Biblioteca
*Júlia — fiz essas anotações nos primeiros meses pra não esquecer nada. Se tiver alguma coisa errada me fala!*

---

## ANTES DE QUALQUER COISA — Verificar se o usuário está cadastrado

Toda operação começa aqui. Sem usuário cadastrado, não dá pra fazer nada.

**Como verificar:**
1. No BiblioFIP, vai em **Usuários > Buscar**
2. Digita o nome ou o CPF
3. Se aparecer o nome → confere se o status está **Ativo**
   - Se estiver **Bloqueado** → não pode fazer empréstimo nem reserva. Precisa verificar se tem multa em aberto e registrar o pagamento primeiro
   - Se não aparecer → usuário não está cadastrado, precisa fazer o cadastro

**Cadastro de usuário (campos obrigatórios):**
- Nome completo
- CPF (o sistema valida automaticamente)
- E-mail
- Telefone
- Perfil: Aluno, Professor ou Funcionário
*(a Ana cadastra quando é alguém diferente, tipo visitante)*

---

## EMPRÉSTIMO

**Antes de registrar, verificar:**
1. Usuário está cadastrado? *(ver acima)*
2. Usuário está com status Ativo? Se tiver multa → resolve primeiro
3. O livro está disponível? *(quantidade disponível > 0 no sistema)*

**Passo a passo:**
1. Vai em **Empréstimos > Novo Empréstimo**
2. Seleciona o usuário pelo nome ou CPF
3. Seleciona o livro pelo título ou número de tombo
4. A data de empréstimo já aparece automática (data de hoje) — não precisa digitar
5. A data de devolução também aparece automática — sempre **7 dias** a partir de hoje
6. Clica em Confirmar
7. O sistema já atualiza a disponibilidade do livro sozinho

**Atenção:**
- Sistema não deixa confirmar se usuário estiver bloqueado
- Sistema não deixa confirmar se o livro não tiver disponibilidade
- Sempre confere o nome do usuário e o título do livro antes de confirmar — já errei isso uma vez

---

## DEVOLUÇÃO

**Passo a passo:**
1. Vai em **Empréstimos > Registrar Devolução**
2. Busca pelo nome ou CPF do usuário
3. Aparecem os empréstimos ativos — seleciona o livro que está sendo devolvido
4. A data de devolução aparece automática (data de hoje)
5. Informa o **estado do livro:**
   - **Bom** → devolução normal
   - **Danificado** → o sistema gera uma cobrança adicional (acho que é R$ 20,00, mas confirma com a Rosa ou Ana)
6. Clica em Confirmar

**O sistema faz automaticamente:**
- Atualiza a disponibilidade do livro
- Se devolveu depois da data prevista → já gera a multa na hora, aparece na tela

**Se tiver reserva para o livro:**
- O sistema avisa que tem alguém na fila de reserva
- A gente anota no caderno de reservas pra avisar a pessoa *(ainda não tem isso automático no BiblioFIP)*

---

## MULTAS

**Como funciona:**
- A multa é gerada automaticamente quando registra a devolução atrasada
- Valor: **R$ 1,00 por dia de atraso** *(conta todos os dias, incluindo sábado e domingo)*
- O sistema bloqueia o usuário automaticamente quando tem multa em aberto

**Como ver as multas de um usuário:**
1. Vai em **Usuários > Buscar** e abre o cadastro do usuário
2. Vai na aba **Multas** — aparecem todas as multas, pagas e pendentes

**Registrar pagamento de multa:**
1. Abre o cadastro do usuário
2. Aba **Multas** → seleciona a multa pendente
3. Clica em **Registrar Pagamento**
4. Confirma o valor
5. O sistema desbloqueia o usuário automaticamente depois do pagamento

*(aqui a gente só aceita dinheiro mesmo, pelo menos é o que eu faço)*

---

## RENOVAÇÃO

**Quando o usuário quer mais prazo sem devolver:**
1. Vai em **Empréstimos > Renovar**
2. Busca pelo usuário
3. Seleciona o empréstimo que quer renovar
4. O sistema calcula a nova data automaticamente — mais **7 dias** a partir de hoje
5. Confirma

**Atenção:**
- Não pode renovar se o empréstimo já está **atrasado** — precisa devolver e pagar a multa primeiro
- *(acho que dá pra renovar mais de uma vez se precisar, mas não tenho certeza — pergunta pra Rosa)*

---

## RESERVAS

*Isso ainda é no caderno físico, o BiblioFIP não tem essa função direito.*

**Quando o usuário quer um livro que está emprestado:**
1. Verifica se o livro está realmente indisponível no sistema
2. Pega o **Caderno de Reservas** (fica no balcão)
3. Anota:
   - Nome do usuário
   - CPF
   - Título do livro
   - Data da reserva
4. Explica para o usuário que quando o livro for devolvido, a gente entra em contato

**Quando o livro é devolvido e tem reserva:**
- O sistema avisa (quando a gente registra a devolução)
- Anota no caderno que o livro está disponível
- Liga ou manda mensagem para o usuário *(a gente tem o telefone e e-mail no cadastro)*
- O usuário tem uns **2 ou 3 dias** pra vir buscar — depois a reserva perde a vez

---

## VERIFICAR DISPONIBILIDADE DE LIVRO

1. Vai em **Acervo > Buscar**
2. Digita o título, autor ou número de tombo
3. Confere o campo **Quantidade Disponível**
   - Se for maior que 0 → pode emprestar
   - Se for 0 → livro indisponível, pode fazer reserva no caderno

---

## DICAS QUE APRENDI NA PRÁTICA

- Sempre busca o usuário pelo CPF quando tiver dúvida no nome — evita confundir pessoas com nomes parecidos
- Antes de qualquer operação, confere o status do usuário — economiza tempo
- Se o BiblioFIP travar (e vai travar), fecha e abre de novo. Se não resolver, chama a Rosa
- Livros da estante de **Referência** ficam só pra consulta ali mesmo — acho que dá pra emprestar por 1 dia só, mas nunca fiz isso, pergunta pra Ana
- Sempre confirma o número de tombo quando for registrar empréstimo de livros com títulos parecidos