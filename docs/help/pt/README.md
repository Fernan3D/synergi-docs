# Ajuda — Synergi

**Idioma:** [Español](../es/README.md) · [English](../en/README.md) · Português · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Italiano](../it/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md)

O Synergi é um quadro de tarefas para equipas pequenas (2–8 pessoas). Serve para videojogos e para outros tipos de trabalho, conforme o modelo e o enfoque do projeto. Funciona no ambiente de trabalho (Windows), com dados **local-first** e sincronização opcional entre PCs.

[imagen]

---

## Início

Em **Início** cria projetos, abre os guardados ou entra num projeto partilhado.

A barra superior mostra o logótipo Synergi (volta ao Hub), avisos e os botões da janela. Dentro de um projeto vê também o ícone e o nome do projeto, as vistas, o perfil, **Equipa** e **Partilhar**.

| Ação | O que faz |
|------|-----------|
| **Novo projeto** | Nome, ramo ou enfoque, pasta de dados e modelo de fluxo |
| **Projetos guardados** | Cartões locais ou partilhados em que já participa |
| **Arquivados** | Projetos arquivados; pode restaurá-los |
| **Entrar** | Entra num projeto partilhado; pode escolher a pasta de dados |

[imagen]

Na barra lateral: **Novidades**, **Ajuda**, **Tutoriais** e **Opções** (perfil, tema, idioma, formato de data, início do dia, avisos de ambiente de trabalho e som).

### Ramo ou enfoque e pasta de dados

Ao criar um projeto escolhe o **ramo ou enfoque** (videojogos, software, produto, marketing, design, audiovisual, arquitetura, investigação, eventos ou operações). Isso orienta tipos de documento e o trabalho habitual.

Também pode escolher em que pasta se guardam anexos, documentos e cópias. Se não escolher nenhuma, usa-se a pasta predefinida do Synergi.

Num projeto já criado, o painel de Início permite **mover os dados para outra pasta**. Em **Opções do projeto** pode alterar o ícone e a **densidade** dos cartões desse projeto.

---

## Vistas do projeto

Dentro de um projeto muda de vista com o menu superior ou o teclado:

| Tecla | Vista |
|-------|--------|
| `1` | Quadro (Kanban) |
| `2` | Lista |
| `3` | Roadmap (marcos) |
| `4` | Calendário |
| `5` | Documentação do projeto |

`Ctrl+K` abre a paleta para procurar uma tarefa, mudar de vista ou lançar uma ação. `Ctrl+Z` anula a última alteração de tarefas no quadro; `Ctrl+Shift+Z` ou `Ctrl+Y` refaz.

[imagen]

**Quadro:** colunas segundo o modelo do projeto; arraste cartões ou use **Mover para…**.

**Lista:** tabela com filtros. O botão **Colunas** mostra ou oculta campos. Seleção múltipla para mover etapa, atribuir, prioridade ou arquivar em lote.

**Roadmap:** marcos em faixas. As barras usam a **data de início** e a **data limite**. Em cada marco mostra-se o progresso das tarefas ligadas.

**Calendário:** pinta cada tarefa na **data limite** (ou na de início se não houver limite). Há vista **Mês** e **Semana**. **Ir para hoje** volta ao mês ou à semana atual. **Agenda de hoje** abre só as tarefas de hoje, sem mover o calendário.

---

## Calendário

- Clique num dia: agenda com as 24 horas em intervalos de 2 horas. O dia começa à hora configurada em Opções (por predefinição, 6:00).
- Clique num intervalo horário: cria uma tarefa a essa hora.
- Clique numa tarefa da agenda: abre o detalhe maximizado. Clique fora ou `Esc` volta à agenda; `Esc` outra vez fecha o dia.
- Arraste uma tarefa para outro dia, outra hora ou **Sem data**.
- As tarefas sem data aparecem sob o mês ou a semana, em lista.
- Uma linha vermelha marca a hora atual na vista semana e na agenda do dia.
- A **duração** pinta um bloco na agenda.
- As repetições (todos os dias, todas as semanas, todos os meses, dias ou datas concretas, ou personalizada) veem-se mais ténues do que as tarefas reais.

A data limite não pode ser anterior à de início.

---

## Tarefas

- **Clique** num cartão ou linha: abre o detalhe à direita.
- **Segundo clique** na mesma tarefa: maximiza o detalhe. No quadro também vale o duplo clique.
- Clique no centro, onde não há tarefa: fecha o detalhe lateral. Filtros e organização não o fecham.
- Na vista maximizada, `←` `→` mudam de etapa e `↑` `↓` de tarefa.
- **`C`**: nova tarefa na primeira etapa.
- **`Esc`**: fecha maximizada, detalhe ou agenda.

No detalhe pode editar título, descrição, etapa, atribuição, seguidores, prioridade, disciplina, datas, duração, repetição, campos personalizados, checklist, imagens, documentação anexa, ferramenta/software, subtarefas, dependências e comentários.

A **disciplina** é uma lista (design, arte, código…) e admite valores próprios do projeto. Os **marcos** funcionam da mesma forma.

[imagen]

### Seguidores, menções e campos

- **Seguir** uma tarefa: recebe avisos da sua atividade.
- Nos comentários, `@nome` menciona alguém da equipa.
- O administrador pode definir e **editar campos personalizados** (texto ou número). Servem na pesquisa, nos filtros e na ordenação.

### Subtarefas e épicas

- Uma tarefa **épica** pode ter tarefas filhas.
- Uma tarefa normal pode ter **subtarefas** (`parentTaskId`).
- **×** numa subtarefa **desvincula-a** do pai; não apaga o cartão do quadro.

### Dependências

- **Depende de** lista predecessores que devem estar resolvidos antes de trabalhar a tarefa.
- Não são permitidos ciclos. Se eliminar uma tarefa predecessora, a dependência limpa-se nas outras.

[imagen]

### Bloqueio e bugs

- Marque **bloqueada** com motivo; retire-a quando estiver resolvido.
- Tipo **bug** com gravidade para triagem.

---

## Filtros e caixa

- Barra lateral de filtros guardados e vista **Triagem**.
- **+ Filtro** inclui data: atrasadas, hoje, esta semana ou sem data.
- No resumo do projeto, **Atrasadas** lista as tarefas vencidas.
- Opção para **incluir subtarefas** nos resultados.
- A pesquisa olha para o título e os restantes campos, incluindo os personalizados.

[imagen]

---

## Equipa e sincronização

### Projeto local

Só existe no seu PC até o partilhar como **administrador central**.

### Projeto partilhado

1. O administrador central ativa a partilha e entrega o caminho/código.
2. Os outros membros usam **Entrar** em Início.
3. A sincronização periódica mantém o quadro e os metadados alinhados; os anexos podem descarregar em segundo plano.

[imagen]

| Função | Resumo |
|--------|--------|
| **Administrador central** | Convida, aprova pedidos, permissões, opções do projeto |
| **Segundo em comando** | Pode assumir se faltar o central |
| **Membro** | Conforme permissões: criar/editar só o próprio ou o atribuído |

Os pedidos de acesso aceitam-se ou recusam-se em **Partilhar**. **Sair do projeto** está nas propriedades (painel de Início e engrenagem).

Em **Opções do projeto** (engrenagem): partilhar, campos personalizados, densidade, exportar/importar, arquivar ou sair do projeto.

Estado no cartão de Início: sincronizado, pendente, sem ligação ao central, progresso de ficheiros.

---

## Avisos

A campainha mostra atribuições, menções, atividade de tarefas que segue e vencimentos. O contador de não lidos é vermelho. Cada aviso pode ser apagado. O ícone da bandeja mostra um ponto vermelho se houver avisos por ler.

Se a janela não tiver o foco, o Windows pode mostrar um aviso de ambiente de trabalho (ícone do Synergi). Só chega se a tarefa estiver atribuída a si ou se a seguir. Em **Opções** pode desativar esses avisos, escolher os tipos ou mudar o som; ao escolher um som, reproduz-se uma prova.

Um clique no aviso de ambiente de trabalho abre o projeto e o detalhe da tarefa, também a partir de Início.

Se alterar a hora de uma tarefa já avisada, o lembrete pode voltar a sair quando corresponder.

[imagen]

---

## Atalhos de teclado (resumo)

| Tecla | Ação |
|-------|------|
| `C` | Nova tarefa (primeira etapa) |
| `Esc` | Fechar maximizada, detalhe ou agenda |
| `←` `→` | Vista maximizada: etapa anterior ou seguinte |
| `↑` `↓` | Vista maximizada: tarefa anterior ou seguinte |
| `1`–`5` | Mudar de vista |
| `Ctrl+K` | Procurar tarefa, vista ou ação |
| `Ctrl+Z` | Anular alteração de tarefas no quadro |
| `Ctrl+Shift+Z` / `Ctrl+Y` | Refazer |

---

## Tutoriais passo a passo

- [Índice de tutoriais](../../tutorials/pt/README.md)
- [Criar o seu primeiro projeto](../../tutorials/pt/01-crear-proyecto.md)
- [Quadro e vistas](../../tutorials/pt/02-tablero-y-vistas.md)
- [Detalhe da tarefa](../../tutorials/pt/03-detalle-de-tarea.md)
- [Equipa e sincronização](../../tutorials/pt/04-equipo-y-sincronizacion.md)
- [Subtarefas e dependências](../../tutorials/pt/05-subtareas-y-dependencias.md)

---

## Sugestões e suporte

Na app: **Ajuda → Enviar sugestão** (abre o cliente de correio).

Versão instalada: em Início, no fundo do menu lateral (`Synergi x.x.x`).

---

*Documentação de utilizador do Synergi. Atualiza-se com cada versão.*


## Modelos de cartões e importação

Em **Opções do projeto → Modelos de cartões**, selecione um cartão, dê um nome ao modelo e salve. Use **Usar modelo** na coluna de destino. Os campos são copiados e os itens da lista são desmarcados. Os modelos ficam neste computador, por projeto.

Em **Opções do projeto → Importar cartões**, o administrador central escolhe um CSV com cabeçalhos ou um JSON de quadro do Trello. Associe os campos e etapas, confira a prévia e adicione os cartões. O JSON inclui etiquetas e listas de verificação. Comentários, anexos e cartões arquivados do Trello ficam de fora.
