# Controle de Estoque

Aplicacao web para microempreendedores acompanharem produtos, entradas e saidas
de estoque e itens que precisam de reposicao.

## Executar localmente

No PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
$env:DJANGO_DEBUG = "true"
$env:DJANGO_SECRET_KEY = "chave-local-apenas-para-desenvolvimento"
python manage.py migrate
python manage.py runserver
```

Abra `http://127.0.0.1:8000/`. Em modo de desenvolvimento, a aplicacao usa
SQLite se `DATABASE_URL` nao estiver definida. Para producao, configure
`DJANGO_DEBUG=false`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS` e
`DATABASE_URL` para PostgreSQL. Nao reutilize a chave de exemplo em producao.

Na primeira visita, crie uma conta usando usuário e senha — e-mail não é
solicitado nem confirmado. Depois, use o painel para cadastrar produtos
(incluindo saldo inicial), pesquisar o catálogo, registrar entradas/saídas,
consultar histórico e arquivar itens sem apagar movimentações. Cada conta vê
somente os próprios dados.

O catálogo também permite filtrar produtos para reposição, ordenar por nome ou
saldo e exportar o resultado filtrado em CSV. O menu **Relatórios** apresenta
movimentações por data e tipo. O custo unitário é opcional; quando informado,
o painel calcula o valor estimado do estoque em reais (R$), sem representar
preço de venda ou lucro.

Para validar a base:

```powershell
pytest
ruff check .
ruff format --check .
```

## Escopo inicial

O MVP esta sendo definido em [specs/001-controle-estoque-mvp/spec.md](specs/001-controle-estoque-mvp/spec.md).
As premissas tecnicas e a estrutura proposta estao em
[specs/001-controle-estoque-mvp/plan.md](specs/001-controle-estoque-mvp/plan.md).

## Fluxo SDD

1. Revise a especificacao e as premissas do MVP.
2. No Copilot Chat, use `/speckit-clarify` para ajustar regras ainda incertas.
3. Use `/speckit-plan` e `/speckit-tasks` para refinar o desenho e as tarefas.
4. Rode `/speckit-analyze` antes de implementar com `/speckit-implement`.

As decisoes de produto e arquitetura devem ser atualizadas nos documentos SDD
antes de ampliar o codigo.
