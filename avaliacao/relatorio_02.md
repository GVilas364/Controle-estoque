# Relatório — Controle de estoque — semana 2

## Viabilidade

- Grupo: Dupla 03
- Integrantes: Guilherme Vilas Boas Fagundes e Mariano de Souza Negrão
- Link enviado: https://github.com/GVilas364/Controle-estoque/blob/main/constitution.md
- Arquivo que abre: https://github.com/GVilas364/Controle-estoque/blob/main/constitution-controle-estoque.md
- Veredito: Atende

O `constitution.md` citado não abre. O arquivo na `main` é `constitution-controle-estoque.md`. Nele, os dois aprovam a spec e os critérios antes de cada funcionalidade. Um integrante revisa o merge do outro. Se a alteração veio de agente, pelo menos um integrante aprova antes da branch principal. O agente não aprova o próprio trabalho e não faz merge sozinho.

## SWOT

### Forças

A faixa do agente está concreta. Depois da tarefa aprovada, ele pode versionar, numa branch, Python, tela simples, acesso ao SQLite de cadastro, consulta e atualização, testes e documentação, e correção que não mude o requisito. Precisa de autorização para mudar spec, estrutura do banco, apagar ou recriar o SQLite, trazer serviço externo, mudar regra de quantidade ou preço, e excluir arquivo ou registro. As regras de integridade, de requisito e de revisão antes do merge cabem neste estoque.

### Fraquezas

O link da entrega não é o arquivo. Quem abre o caminho enviado não acha a constitution. A numeração repete a seção 3. A validação de nome, quantidade e preço está na constitution e, ao mesmo tempo, é remetida à spec: a regra existe, o critério numérico ainda não.

### Oportunidades

Trocar o link do PDF para `constitution-controle-estoque.md`, ou copiar esse texto para o caminho que foi enviado. Na spec da próxima semana, escrever o que é quantidade inválida, porque a constitution já exigiu essa validação e deixou o detalhe para a spec.

### Ameaças

Um agente que recrie o banco para “organizar” quebra a regra 5, mesmo que o cadastro pareça limpo. Merge feito por quem pediu o commit à IA, sem o outro integrante, deixa a regra 3 só no arquivo.

## Stack técnica

**Parecer: A constitution fixa Python e SQLite.** O arquivo diz armazenamento em SQLite, não em JSON. O agente pode escrever o acesso ao banco da tarefa aprovada e não pode apagar, recriar nem migrar esse banco sem autorização da dupla.

Não há outra linguagem. A IDE não entra na regra. A troca em relação à ideia da semana 1 é o SQLite no lugar de um arquivo JSON, e está escrita na constitution.

## Recomendação

**Mantenham este texto e façam o link da entrega abrir nele.**

Os dois aprovam a spec. Um aprova o merge do outro. A IA escreve Python, teste e acesso ao SQLite na branch, sem apagar o banco e sem mudar requisito sozinha. A spec é que deve dizer o que é uma quantidade inválida.
