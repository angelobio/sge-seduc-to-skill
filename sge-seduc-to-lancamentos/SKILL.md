---
name: sge-seduc-to-lancamentos
description: Lança no SGE da SEDUC-TO frequência diária e em lote, conteúdo aplicado (inclusive a partir de planos existentes), planejamento das eletivas (ementa e plano mensal) e notas do bimestre. Compatível com fluxos de navegador do Claude e do ChatGPT Work. Use quando o professor pedir para lançar faltas, conteúdos, planejamentos ou notas no SGE.
---

# Lançamentos no SGE da SEDUC-TO

**Versão 1.8 · 04/12/2026**
Guia genérico para professores da rede estadual de Tocantins (SEDUC-TO).
Sistema: https://sge.seduc.to.pontoid.com.br/

Este guia mostra como lançar frequência diária, conteúdo aplicado, o planejamento das eletivas e as notas do bimestre no SGE, com as armadilhas já encontradas. Quase todos os erros no SGE acontecem por clicar ou digitar no lugar errado depois que a tela muda (rolagem, lista aberta, aviso na frente). Por isso, olhe a tela antes de cada clique e confira o resultado depois de cada ação.
## Regras gerais

1. **Login é do professor.** Não digite senha nem dados de acesso. Se a sessão cair, peça que ele entre de novo.
2. **Confira a turma antes de tudo.** O seletor Turma traz a turma regular (ex.: 13.04/EM.INT-ANL - Integral, etiqueta Escolarização) e a eletiva com o mesmo número (opção [Diversificada] com o nome da eletiva, etiqueta Diversificada). São registros diferentes.
3. **Salve item por item.** Se a conexão cair com um formulário aberto, o que não foi salvo se perde. Depois de salvar aparece "Sucesso!"; clique em OK antes de seguir.
4. **Não exclua e não envie sem pedido.** Salvar faz parte do lançamento pedido. Excluir e enviar (submeter) planejamentos são decisões do professor.
5. **Opção que não existe no SGE:** escolha a mais próxima e registre a escolha no resumo final. O professor prefere isso a interromper o trabalho.
6. **Ritmo:** depois que o professor aprovar o conteúdo, siga até o fim sem pedir licença a cada etapa.
7. **Textos:** transcreva fielmente o material do professor, sem travessão (use dois-pontos, vírgula ou ponto) e sem marcações de markdown (asteriscos, cerquilhas, [x]), porque os campos do SGE aceitam só texto simples.

## Navegação

- **Turma:** lista com busca, no topo da página.
- **Botões da turma:** Estudantes, Avaliação, Conteúdo Aplicado, Frequência (abre Diário de Classe e Frequência Diária), Horário de Aula, Parecer, Planejamento, Notas. Turmas regulares também têm Antrop. e Ficha Médica e Tarefas.
- **Diário de Classe** (Frequência › Diário de Classe): escolha o componente e o mês e clique em Gerar. Dias em vermelho estão pendentes; em verde, concluídos. Use para saber o que falta lançar.

## 1. Frequência diária

1. Selecione a turma da aula.
2. Frequência › Frequência Diária.
3. Clique em Data da Aula, digite a data só com números (ddmmaaaa, ex.: 05112026) e tecle Tab. A lista carrega com uma coluna por aula do dia (componente e horário).
4. Todos começam com **P**. Para lançar falta, clique no P do estudante: vira **F**. Um novo clique volta para P.
5. **J** (justificativa) é lançada pela assistente social, não pelo professor. Não marque J.
6. A linha Ações Gerais aplica P à coluna inteira.
7. Dia com mais de uma aula: marque a falta em cada coluna em que o estudante faltou. Se o professor não especificar, marque em todas as aulas do dia e avise no resumo.
8. **Nomes:** o professor costuma dar só o primeiro nome, às vezes com outra grafia (ex.: Tiago para Thiago). Leia a lista inteira pelo texto da página, localize cada estudante e, havendo dois candidatos, pergunte antes de marcar.
9. **Clique que não registra:** clique, espere 1 a 2 segundos e confira. Se continuar P, clique uma vez e confira de novo. Evite cliques seguidos, porque o segundo clique registrado desfaz o primeiro.
10. Antes de salvar, confira que só os estudantes indicados estão com F.
11. Salvar (fim da lista). Mensagem esperada: "Frequência salva com sucesso!".
### 1.1 Frequência em lote (presença para todos) pelo Diário de Classe

Use quando o professor pedir presença para todos os estudantes em todos os dias pendentes de um período.

1. Selecione a turma e abra Frequência › Diário de Classe.
2. Escolha o Componente Curricular (ex.: ESTUDO ORIENTADO) e, em Mês, o mês a conferir. Para listar só o que falta, marque **Somente Frequência Não Concluída**. Clique em **Gerar** e desça a tela até a grade.
3. Leia as colunas de dia: **verde** = frequência concluída; **vermelho** = frequência não concluída (pendente). Legenda na própria tela: presença "*", falta "F", abono "A", falta justificada "J".
4. Trocar de mês: role ao topo, clique em Mês, digite o nome do mês, tecle Enter e clique em Gerar de novo (a grade não recarrega sozinha). Confira cada mês pedido, um por vez, com captura de tela. Gere o mês escolhido antes de usar o botão do passo 5: com o filtro mensal o SGE não pede a data inicial, o que evita o erro de data inicial no preenchimento em lote.
5. Regra do professor: havendo um ou mais dias vermelhos **já ocorridos**, clique em **Informar todos como presentes** (botão logo acima da grade) para lançar presença para todos.
6. **Dia futuro não se lança.** Dias que ainda não aconteceram também aparecem em vermelho. O botão age sobre a grade do mês, então, se os únicos dias vermelhos forem futuros, não clique: avise o professor e deixe para depois da data. Compare sempre com a data de hoje antes de clicar.
7. Estudantes com status especial (ex.: Decisão Judicial) aparecem com "-" nas colunas e não recebem marcação.
8. Depois de clicar, aguarde o aviso "As presenças foram preenchidas", feche-o, gere o mês de novo e confira que as colunas passaram a verde. Com o filtro Somente Frequência Não Concluída marcado, a lista sem datas já ocorridas também comprova a conclusão. Datas futuras podem continuar aparecendo: não lance antecipado.
9. O Diário vale só para a turma e o componente abertos. Outras turmas ou componentes exigem repetir o roteiro.
10. **Exceções individuais** (falta de um estudante em dia pendente ou registro parcialmente preenchido): use a Frequência Diária (seção 1), selecione a data, confira estudantes e horários, mantenha os estados já registrados e aplique só as alterações confirmadas pelo professor. Não deduza faltas por padrão histórico sem confirmar a identidade e as datas. Não altere faltas justificadas (J) nem abonos (A). Confirme o salvamento e confira de novo no Diário de Classe.

Teste de 04/12/2026 (turma de Estudo Orientado): outubro e novembro já estavam todos em verde; em dezembro só os dias futuros estavam em vermelho, então nada foi lançado.

## 2. Conteúdo aplicado

1. Selecione a turma (na eletiva, a opção [Diversificada]).
2. Conteúdo Aplicado › Adicionar.
3. Data da Aula.
4. Componente Curricular (nas eletivas: ELETIVAS - 40H).
5. Horário: seleção múltipla com os horários do dia (ex.: 10:20 às 11:10 e 11:10 às 12:00); cada horário escolhido vira uma etiqueta no campo. Aos sábados o campo aparece como **Horário Diferencial**.
6. Tipo: Conteúdo, Atividade ou os dois.
7. Descrição: o conteúdo da aula, curto e direto.
8. Salvar.

Como organizar os registros:
- Aulas geminadas com o mesmo conteúdo podem ir num só registro, com os dois horários marcados. Quando cada aula tem conteúdo próprio, faça um registro por horário.
- Lance apenas os dias já liberados (em vermelho no Diário de Classe). Dias futuros ficam para depois.
- Confira o que já foi lançado antes de começar, para não duplicar.
- Datas sem aula correspondente no plano: não invente conteúdo. Combine com o professor.

Turmas de Estudo Orientado (Itinerário Formativo, ex.: 33.03/EM.INT-ANL):
- Cada dia tem 3 aulas. Um registro por horário, cada um com sua habilidade, objeto e atividade, salvo se o professor indicar o contrário.
- Os dias de aula variam por turma: a 33.03 não tem o mesmo calendário das outras turmas de Estudo Orientado. Não presuma a sequência de uma turma em outra; confirme os dias em vermelho no Diário de Classe da turma em questão.
- Os horários mudam por data: na 33.03, até 23/09/2026 as aulas eram 08:20, 10:20 e 11:10; de 30/09 em diante aparecem 09:30, 10:20 e 11:10 (confirmar com o professor). Leia a lista de Horário conforme a data antes de escolher.
- Redação das habilidades: copie a habilidade como está no documento do projeto (BNCC, Referenciais ou Descritores), sem resumir.
- Lance somente até a data pedida pelo professor, mesmo que o Diário mostre dias pendentes depois dela. Dias sem aula (ex.: 14/10 em 2026) não recebem registro.
- Ordem obrigatória no formulário: (1) Data da Aula, (2) Componente Curricular, (3) Horário, (4) textos. Escolher o Componente ou o Horário redesenha o formulário e apaga o que já foi digitado nos campos de conteúdo. Digite os textos só depois dos dois primeiros.
- Campo "Habilidades" (com busca) tem bug: mostra "Nenhum resultado encontrado" e não grava. Escreva a habilidade completa no campo "Outros" que fica logo abaixo do rótulo OUTROS, em baixo de "Habilidades" (não no campo de busca).
- "Objeto de Conhecimento" também tem busca. Escreva o objeto no campo "Outros" logo abaixo de "Objeto de Conhecimento".
- Atividades/Observações: campo de texto no fim do formulário.
- Antes de digitar em cada campo, clique no centro da caixa e tecle Ctrl+A; depois digite. Sem isso, o texto antigo fica e aparece duplicado.
- A tela muda de posição depois de cada escolha (Componente, Horário) e de cada rolagem. Tire uma captura antes de clicar em qualquer campo de conteúdo; clique fora da caixa (ex.: na margem) se a seleção de texto da página ficar marcada.
- Componente Curricular: o primeiro clique depois de digitar a data às vezes não abre a lista. Se não aparecer ESTUDO ORIENTADO, clique de novo e confira com captura. Se a lista fechar sozinha, clique uma terceira vez.
- Salvar: use a seta ao lado de Salvar e escolha "Salvar e Adicionar Novo" para seguir ao próximo horário. Depois de "Sucesso! Dados salvos com sucesso!", clique em Ok.
- Listagem de Registros (Conteúdo Aplicado): serve para todas as disciplinas. Filtros: Período, Mês, Data Início e Data Final (digite ddmmaaaa e tecle Tab), Situação, Componente Curricular (com a opção Todos quando há mais de um componente) e busca. Use Data Início e Data Final para conferir cada dia lançado. O filtro some ao trocar de aba. Leia o texto da página (get_page_text), pois a lista pagina (10, 15, 20, 25 ou 100 por página).
- Resumo de Registros: mostra Previstos, Registrados e Faltantes por bimestre e componente. Considera só os conteúdos aplicados até a data atual. Use-o para confirmar que nada ficou faltando depois do lançamento.
- Mapa de Registros: dias em vermelho são pendentes, verdes concluídos e azuis futuros ou de hoje. O contador de cada mês ("X de Y registrados") mostra quantos horários já foram lançados.
- Alerta "Não é possível lançar conteúdo aplicado, pois a data escolhida é maior que a data atual": redigite a data, confira e siga. Em 2026 o alerta apareceu uma vez para 04/11 e não alterou os dados.
- Se o navegador não responder (tempo esgotado ou janela coberta), não repita a ação às cegas: leia a página com get_page_text, confira o que foi salvo e só então continue.
### 2.1 Conteúdo aplicado de Biologia, Física, Química e suas Práticas Experimentais (turmas regulares)

Vale para as turmas regulares (etiqueta Escolarização) e para os três componentes da área: Biologia, Física e Química, cada um com a sua Prática Experimental. A lógica é a mesma nos três; os exemplos abaixo usam Biologia. Primeiro teste feito com Práticas Experimentais de Biologia.

**Descobrir o que falta lançar:**
1. Listagem de Registros, filtro Componente Curricular (o seletor traz Todos e cada componente do professor) e Mostrar 100 registros. Leia o texto da página: o último registro é o mais recente da lista.
2. Horário de Aula da turma (vigência atual) mostra em que dia e horário cada componente é dado. Os horários mudam por turma e por vigência: confira antes de lançar.
3. Mapa de Registros: dias em vermelho são pendentes, mas o mapa mistura os componentes. Cruze os vermelhos com os dias da semana do componente. Feriados não aparecem em vermelho.

**Fonte do conteúdo:** o professor anexa um arquivo .md com os conteúdos por bimestre (colunas: nº da aula, habilidade BNCC, BNCC Computação nas Práticas, objeto de conhecimento, atividades/observações). Cada aula lançada avança uma linha da sequência: descubra qual foi a última aula registrada (compare o objeto de conhecimento) e continue dali. Não invente conteúdo para dias sem aula prevista.

**Campos do formulário, na ordem que funcionou:**
1. Data da Aula (ddmmaaaa + Tab). O formulário demora 2 a 3 segundos para carregar os demais campos.
2. Componente Curricular (a disciplina ou a sua Prática: BIOLOGIA, FÍSICA, QUÍMICA, PRÁTICAS EXPERIMENTAIS - BIOLOGIA, PRÁTICAS EXPERIMENTAIS - FÍSICA ou PRÁTICAS EXPERIMENTAIS - QUÍMICA).
3. Horário (seleção; clique na etiqueta do horário).
4. Esse conteúdo aplicado é interdisciplinar?: ligar para Sim. O SGE mostra "Aguarde..." por um instante; só depois libera o Componente Curricular Associado. Regra: a Prática é associada à sua disciplina e a disciplina à sua Prática (Prática de Biologia com BIOLOGIA; Biologia com PRÁTICAS EXPERIMENTAIS - BIOLOGIA; o mesmo para Física e Química). Testado só em Prática de Biologia; as demais combinações seguem a orientação do professor.
5. Habilidades (BNCC comum): clique no campo, digite o código (ex.: EM13CNT202), espere a opção aparecer e clique nela. A busca funciona nestes componentes (o bug é só do Estudo Orientado).
6. OUTROS abaixo de Habilidades: colar a habilidade da BNCC Computação (ex.: (EM13CO22) texto completo). Só nas Práticas; as disciplinas (Biologia, Física, Química) não têm coluna de Computação no arquivo.
7. Objeto de Conhecimento: o campo de busca é bugado; escrever sempre no OUTROS que fica logo abaixo dele.
8. Atividades/Observações: descrição da atividade do dia, copiada do arquivo.
9. Antes de digitar em cada caixa de texto, clique nela e tecle Ctrl+A. Role o formulário com o cursor na margem esquerda.
10. Salvar, esperar "Sucesso! Dados salvos com sucesso!" e clicar em Ok.

**Conferência:** Listagem de Registros com Data Início e Data Final iguais ao dia lançado. A listagem mostra componente, habilidades, objeto e atividades, mas não mostra o marcador de interdisciplinar.

Habilidades de Computação: use o texto da BNCC Computação oficial, como consta no arquivo do professor (os textos de alguns planos antigos não correspondem ao oficial).

### 2.2 Conteúdo aplicado de História, a partir do planejamento existente

Fluxo validado em História pelo Professor Nilo Freitas, no ChatGPT Work. Biologia, Física, Química e suas Práticas seguem a seção 2.1, inclusive com o objeto de conhecimento sempre no Outros. Em outros componentes, confirme com o professor antes de usar o seletor curricular.

1. Planejamento › Plano de Aula: pesquise e localize o mês, o componente e a turma. Consulte habilidades, objetos de conhecimento e metodologias do plano sem modificá-lo.
2. Conteúdo Aplicado › Mapa de Registros e Resumo de Registros: identifique os dias pendentes por componente e horário, separando aulas futuras e disciplinas diferentes. Consulte a Listagem de Registros para ver a sequência didática e evitar duplicidade.
3. Cruze o conteúdo planejado com o que o professor confirma ter sido ministrado. Plano não comprova que a aula aconteceu. Se faltar plano ou informação, sinalize e peça confirmação antes de registrar.
4. Em Adicionar, preencha nesta ordem: data, componente curricular, horário(s), depois habilidades e objeto de conhecimento. Selecione a habilidade cadastrada correspondente ao plano; selecione o objeto cadastrado quando houver e use Outros para detalhar o tema.
5. Aulas geminadas: um só registro com os dois horários, apenas quando o conteúdo for o mesmo. Não use multiturma sem confirmar turmas, horários e conteúdos.
6. Estudo Orientado: siga as regras da seção 2 e o roteiro bimestral do professor, com os últimos registros como referência. Não invente atividades nem metodologias; deixe as observações opcionais vazias quando não confirmadas.
7. Salve e aguarde "Dados salvos com sucesso". Feche o aviso e espere o mapa e a listagem atualizarem antes de concluir que o registro ficou pendente; não repita o lançamento enquanto a atualização estiver em andamento. Confira dia, componente e horários. Se o dia tiver várias disciplinas, verifique a pendência por componente, não só pela cor.
8. Relate o que foi salvo, o que continua pendente, as escolhas feitas e as limitações. Quando o pedido for só de conteúdo, não altere notas, presenças nem planejamentos.

## 3. Planejamento das eletivas

Na turma [Diversificada], o Tipo do Planejamento tem três opções:
- EMENTA DE ELETIVAS
- PLANO DE AULA - ELETIVA - TURMAS DIVERSIFICADAS - ELETIVAS (SEMESTRAL)
- PLANO DE CURSO - PROJETO INTEGRADOR - TURMAS DIVERSIFICADAS - IFA

Para a eletiva, use a **Ementa** (uma por semestre) e o **Plano de Aula** (um por mês do semestre).

Fluxo comum:
1. Escolha o Tipo do Planejamento e clique em **Pesquisar** para ver o que já existe.
2. **Adicionar.** O formulário Planejamento abre; se abrir rolado para baixo, suba ao topo.
3. Componente: ELETIVAS - 40H.
4. Período: na Ementa, Primeiro ou Segundo Semestre; no Plano de Aula, o mês (digite o nome do mês na busca, ex.: Novembro, e clique no resultado).
5. Preencha os campos na ordem, um por vez, conferindo cada um. Antes de rolar, confira que Componente, Período e o primeiro campo ficaram preenchidos.
6. **Salvar**, no fim do formulário. Mensagem: "Sucesso! Dados salvos."
7. O registro fica "Não Enviado". O envio é feito pelo professor.

### 3.1 Ementa da Eletiva

| Campo no SGE | Tipo | Obrigatório |
|---|---|---|
| Tema da Eletiva | texto | sim |
| Temas Contemporâneos Transversais | texto | não |
| Título da Eletiva | texto | sim |
| Carga Horária | texto | sim |
| Forma de Oferta | seleção: Presencial ou Não Presencial | sim |
| Autor(a)/Autores(as) | texto | sim |
| Introdução | texto | sim |
| Justificativa | texto | sim |
| Área do Conhecimento/Componentes Curriculares | texto | sim |
| Competências Gerais | texto (na Ementa é texto livre) | sim |
| Competências Específicas das Áreas de Conhecimento | texto | sim |
| Eixos Estruturantes dos Itinerários Formativos | texto | não |
| Habilidades dos Itinerários associadas às Competências Gerais da BNCC | texto | sim |
| Habilidades dos Itinerários associadas aos Eixos Estruturantes | texto | sim |
| Habilidades/Descritores da Matriz de Recomposição | texto | não |
| Objetos de conhecimento | texto | sim |
| Orientações didático-pedagógicas/Metodologias | texto | sim |
| Entrega/Produto Final | texto | sim |
| Evento de culminância | texto | sim |
| Recursos didáticos | texto | sim |
| Avaliação | texto | sim |
| Referências | texto | sim |

### 3.2 Plano de Aula mensal

| Campo no SGE | Tipo | Obrigatório |
|---|---|---|
| Unidade Temática/Campos de Atuação | texto | não |
| Competências Gerais | seleção múltipla com busca (ver 3.3) | sim |
| Competências Específicas | texto | não |
| Habilidades Específicas por Área de Conhecimento | texto | sim |
| Objetos de Conhecimento | texto | sim |
| Metodologias | texto | sim |
| Avaliação | texto | sim |
| Recursos Didáticos | texto | sim |
| Referências | texto | sim |
| Observações | texto | sim |

- Meses que já têm plano somem da lista de Período. Se o mês não aparece, o plano já existe: edite pelo ícone de lápis na lista.
- Na edição, **Excluir fica ao lado de Salvar**. Confira antes de clicar.

### 3.3 Competências Gerais no Plano de Aula

Clique no campo, digite o termo de busca, espere 1 segundo e tecle Enter. Repita para cada competência. Os nomes no SGE diferem da BNCC; use a equivalência:

| Competência na BNCC | Opção no SGE | Termo de busca |
|---|---|---|
| 1. Conhecimento | 1. Conhecimento | Conhecimento |
| 2. Pensamento Científico, Crítico e Criativo | 2. Pensamento científico, crítico e criativo | Pensamento |
| 3. Repertório Cultural | 3. Senso estético e repertório cultural | Senso |
| 4. Comunicação | 4. Comunicação | Comunicação |
| 5. Cultura Digital | 5. Cultura digital | Cultura digital |
| 6. Trabalho e Projeto de Vida | 6. Autogestão | Autogestão |
| 7. Argumentação | 7. Argumentação | Argumentação |
| 8. Autoconhecimento e Autocuidado | 8. Autoconhecimento e autocuidado | Autoconhecimento |
| 9. Empatia e Cooperação | 9. Empatia e cooperação | Empatia |
| 10. Responsabilidade e Cidadania | 10. Autonomia | Autonomia |

"Responsabilidade" e "Cidadania" não retornam nada na busca; por isso a 10 vai como Autonomia.

## 4. A partir dos arquivos do professor

O professor costuma enviar arquivos .md com a Ementa e os Planos Mensais de cada turma. Cada seção numerada corresponde a um campo do SGE, na mesma ordem. Nos planos, a seção de Competências Gerais traz as competências marcadas com [x]: são essas que entram na seleção.

Ordem que funcionou: as Ementas primeiro, depois os planos de uma turma (agosto a dezembro) e, por último, os da outra turma.

## 4.1 Notas do bimestre (média bimestral)

Use a turma regular (não a eletiva diversificada).

**REGRA: nota só se altera em Avaliação > Notas das Avaliações.** O menu Notas serve apenas para VER (conferir AS1, AS2, AF e a média de cada bimestre de uma vez). O SGE deixa digitar na célula e até salvar, mas o valor volta ao anterior, porque a nota do bimestre é calculada a partir das avaliações. Nunca corrija nota digitando no menu Notas. Para corrigir: Avaliação > Notas das Avaliações, escolha o Período (bimestre) e o Componente Curricular (BIOLOGIA), altere a nota na coluna NT do estudante, Salvar notas das avaliações > Sim > OK. Depois volte ao menu Notas só para conferir.

**Revisão de notas (conferência com a planilha):** leia o menu Notas de BIOLOGIA de cada turma (uma leitura traz os bimestres todos; o SGE lista também transferidos e cancelados, com nomes às vezes escritos diferente da planilha). Compare com a Média Bimestral da planilha, aponte as diferenças ao professor e só então corrija, pela Avaliação, conforme o critério dele (ex.: manter a maior).


**Lançar as notas no SGE:**
1. Em Avaliação > Notas da Avaliação, escolha o Período (bimestre) e o Componente Curricular (a disciplina da base, ex.: BIOLOGIA, nunca PRÁTICAS EXPERIMENTAIS).
2. Digite a nota na coluna NT de cada estudante.
3. Clique em Salvar notas das avaliações > Sim > OK. Sem salvar, nada é gravado.

**Enviar as notas para os alunos (Notas):**
1. Em Notas, escolha a disciplina da base.
2. Clique em Preencher Notas/Faltas.
3. Marque Notas e Faltas do bimestre corrente.
4. Clique em Preencher > Sim. Isso preenche e substitui os valores atuais e calcula as médias.

**Armadilhas:**
- Ao trocar de turma, o componente volta para PRÁTICAS EXPERIMENTAIS. Antes de preencher, abra a seta de Notas e escolha BIOLOGIA. Se a tela mostrar "bloquear notas", o componente está errado.
- Alunos transferidos ou que saíram da escola não recebem nota. Confira a lista do SGE e pule quem não aparece nela ou estiver marcado como transferido.
- A média da planilha (coluna Média Bimestral) é o valor que vai no campo NT. Não recalcule.
## 5. Armadilhas já encontradas

- **Rolagem:** com o cursor sobre uma caixa de texto, só a caixa rola. Role com o cursor na margem esquerda do formulário.
- **Texto no campo errado:** depois de rolar, a posição clicada pode ser outro campo. Confira a tela antes de digitar.
- **Lista aberta:** com uma lista de seleção aberta, o que se digita vai para a busca dela. Feche com Esc e limpe com Ctrl+A e Delete.
- **Período:** logo depois de escolher o Componente, o primeiro clique no Período às vezes só fecha a lista anterior. Clique de novo.
- **Seleções rápidas demais** podem não registrar. Espere 1 segundo entre escolher numa lista e o próximo clique.
- **Forma de Oferta** é seleção: digite Presencial e clique na opção.
- **"Existem N campos obrigatórios que não foram preenchidos":** feche o aviso, leia o texto da página e procure "Campo obrigatório." (os campos ficam em vermelho; em geral são Período e Tema, no topo).
- **Frequência:** clique que não registra (seção 1, item 9).

## 6. Resumo ao professor

Ao terminar, informe em poucas linhas: o que foi salvo (turma, tipo, período), as escolhas feitas por falta de opção no SGE e o que ficou pendente (ex.: envio). Não repita o conteúdo lançado.

## 7. Dados locais

Esta seção fica para o professor preencher com os dados da própria escola antes de usar a skill.

- Escola: nome da escola e município.
- Eletivas: nome da eletiva (componente ELETIVAS - 40H), opção [Diversificada] de cada turma, código da turma e horários.
- Turmas regulares no seletor: as turmas da escola, com etiqueta e horário.

## 8. Compatibilidade com ChatGPT Work

Use o navegador disponibilizado pelo ambiente e deixe o professor fazer a autenticação no SGE. A skill é um guia de operação, não um programa nem uma API. Use os controles visíveis da página e confira o estado da tela depois de cada mudança; evite cliques por coordenadas quando houver controle identificável. Não armazene senhas nem consulte dados fora do escopo. Não publique dados de estudantes, identificadores internos, imagens de diários nem informações privadas.

## 9. Ainda não coberto

- Planejamento das disciplinas da Base (turmas regulares).
- Parecer e Tarefas.

Em telas fora deste guia, descreva ao professor o que aparece e confirme antes de salvar.

## Histórico de versões

- **1.8 · 04/12/2026** · Contribuição e validação prática do Professor Nilo Freitas (ChatGPT Work): filtro Somente Frequência Não Concluída e geração mês a mês na frequência em lote (seção 1.1), exceções individuais pela Frequência Diária, conteúdo aplicado de História a partir do plano existente (seção 2.2), verificação depois de salvar e compatibilidade com ChatGPT Work (seção 8). Mantidas as regras de escolher a opção mais próxima e avisar, de marcar falta em todas as aulas e avisar, e de Informar todos como presentes sem confirmação extra.
- **1.7 · 04/12/2026** · Frequência em lote pelo Diário de Classe (seção 1.1): leitura de verde e vermelho, troca de mês, botão Informar todos como presentes e regra de não lançar em dias futuros.
- **1.6 · 01/12/2026** · Notas: o menu Notas é só para ver; alterações digitadas ali são salvas mas voltam ao valor anterior. Correção de nota é feita em Avaliação > Notas das Avaliações (período, componente, coluna NT). Incluído o roteiro de revisão de notas planilha x SGE.
- **1.5 · 24/11/2026** · Conteúdo aplicado de Biologia, Física, Química e das Práticas Experimentais nas turmas regulares (seção 2.1): como achar o último registro e os dias pendentes, campos extras (interdisciplinar e componente associado), habilidade BNCC comum pela busca, BNCC Computação em Outros, objeto sempre no Outros, ordem do formulário e conferência pela Listagem.
- **1.4 · 10/11/2026** · Estudo Orientado: dias de aula variam por turma; horários mudam por data (33.03: a partir de 30/09); Listagem e Resumo de Registros descritos (valem para todas as disciplinas); alerta de data; redação literal das habilidades.
- **1.3 · 10/11/2026** · Estudo Orientado: ordem do formulário (componente e horário antes dos textos, pois a escolha apaga o que foi digitado), dropdown de componente que exige nova tentativa, Ctrl+A antes de digitar, conferência pela Listagem com filtro de datas, e cuidado com janela coberta.
- **1.2 · 10/11/2026** · Conteúdo Aplicado em Estudo Orientado: campo "Habilidades" com bug, texto colado em "Outros"; "Objetos de Conhecimento" também em "Outros"; 3 aulas por dia; lançamento limitado ao período pedido pelo professor.
- **1.1 · 06/11/2026** · Notas do bimestre: lançamento na Avaliação, envio aos alunos em Notas (Preencher Notas/Faltas), armadilha do componente e alunos transferidos.
- **1.0 · 05/11/2026** · Primeira versão: frequência diária, conteúdo aplicado, ementa e plano de aula mensal das eletivas, equivalência das Competências Gerais e armadilhas do SGE.

Como atualizar: correções e ajustes sobem a versão em 0.1 (1.1, 1.2); módulos novos, como o planejamento da Base, sobem para 2.0. Registre cada mudança aqui, com a data.
