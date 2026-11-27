# Relatório — Controle de estoque — semana 3

## Viabilidade

- Grupo: Dupla 03
- Integrantes: Guilherme Vilas Boas Fagundes e Mariano de Souza Negrão
- Specify: https://github.com/GVilas364/Controle-estoque/blob/main/spec.md
- Plan: https://github.com/GVilas364/Controle-estoque/blob/main/plan.md
- Tasks: https://github.com/GVilas364/Controle-estoque/blob/main/tasks.md
- Veredito: Atende

Os três links abrem na `main`. A spec pede cadastrar nome, quantidade e preço, recusar nome vazio, quantidade que não seja inteiro maior ou igual a zero e preço negativo, gravar no SQLite e listar de novo depois de fechar o programa. Edição, exclusão, entrada e saída, relatórios, usuários e código de barras ficam de fora. O plano repete essa ordem e essa stack. As tarefas T1 a T8 estão desmarcadas e cabem em commits da próxima semana.

## SWOT

### Forças

O recorte do PDF e os três arquivos dizem a mesma coisa. A validação que a constitution deixou para a spec agora tem número: quantidade inteira a partir de zero e preço a partir de zero. O plano manda ajustar a tabela sem apagar o que já existe, que é a regra 5 da constitution. T8 só integra depois da revisão da dupla.

### Fraquezas

O aceite dos dois, exigido pela constitution antes de começar a funcionalidade, não está registrado em nenhum dos três arquivos. T6, “ligar ao restante do sistema”, não diz qual arquivo ou qual tela recebe o cadastro e a lista.

### Oportunidades

A semana 4 pode seguir T1 a T8 na ordem do plano: tabela, cadastro, validação, lista, persistência e revisão. Cada caixa fecha com o commit correspondente.

### Ameaças

Recriar o SQLite para “organizar” a tabela quebra a constitution e o próprio plano. Incluir edição ou exclusão nesta leva tira do recorte o que a spec listou como fora.

## Stack técnica

**Parecer: Adequada.** Python e SQLite são a stack da spec, do plano e da constitution. JSON fica proibido para produto, como a spec escreveu.

Não há outra linguagem nem serviço externo. A troca da semana 1, de JSON para SQLite, continua valendo e está no recorte.

## Recomendação

**Implementem só cadastro e listagem, com a validação já escrita, e registrem o aceite dos dois antes do código.**

Entram nome, quantidade inteira a partir de zero e preço a partir de zero, gravados no SQLite e visíveis de novo ao reabrir o programa. Ficam fora edição, exclusão, entrada e saída, relatório, usuário e código de barras. T6 precisa apontar onde a lista aparece. O banco que já existe não se apaga.
