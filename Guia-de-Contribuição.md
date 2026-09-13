# Guia de Contribuição

## Fluxo de branches

- `developer` é onde todo trabalho em andamento acontece.
- `main` é produção — todo push nela publica uma imagem Docker nova e o ArgoCD sincroniza sozinho no
  cluster.
- Promoção de `developer` pra `main` é **sempre via Pull Request**. `ci.yml` roda os testes
  (`test-app`, `test-api`) em toda PR; assim que os dois passam, `auto-merge.yml` mergeia
  automaticamente — não é preciso clicar em nada.

```bash
git checkout developer
git pull
# ... trabalho ...
git push origin developer
gh pr create --base main --head developer --title "..." --body "..."
```

## Rodando testes localmente antes de abrir PR

```bash
cd app
npx tsc -b          # typecheck
npm run verify-content   # confere a integridade do conteúdo parseado de todos os livros
npm test             # Vitest
```

## Adicionar um livro novo

Ver a seção "Adicionar um livro novo" na página [Arquitetura](Arquitetura) — resumindo:

1. Conteúdo bruto em `kai/<id>/en/xhtml/lw/<code>/`.
2. Entrada em `app/src/data/books.ts`.
3. Config de equipamento em `app/src/engine/bookEquipment.ts`.
4. Entrada no mapa `SECTIONS_BY_BOOK` em `app/src/screens/GameScreen.tsx`.
5. `npm run parse-content` + `npm run verify-content`.
6. Testes novos em `app/tests/engine/`.

Antes de implementar, vale ler `equipmnt.htm` e `gamerulz.htm` do livro em busca de regras
específicas (o Livro 2 introduziu o Shield, o Livro 3 desabilitou a isenção de Refeição da
Disciplina Hunting) — nem todo livro é só reskin dos anteriores.

## Convenções de commit

Mensagens descrevem o *quê* de forma direta, sem prefixo obrigatório tipo Conventional Commits — só
título claro no imperativo (ex: "Add Book 3...", "Fix Docker build..."). Commits de `chore:`/`docs:`/
`fix:` aparecem quando fazem sentido, mas não é uma regra rígida do projeto.

## ADRs (Architecture Decision Records)

Decisões de arquitetura relevantes (não triviais, com trade-offs de verdade) viram um ADR em
`docs/adr/`, seguindo o formato leve de Michael Nygard: Status, Contexto, Decisão, Trade-offs
considerados, Consequências. Ver os ADRs existentes para o padrão exato. Quando uma decisão antiga
muda de estado (uma pendência é resolvida, por exemplo), atualiza-se o ADR original em vez de criar
um novo — só abre ADR novo pra uma decisão realmente nova.

## Onde acompanhar o trabalho

- [Issues](https://github.com/dufelizardo/LoneWolf/issues) e o
  [board do Roadmap](https://github.com/users/dufelizardo/projects/9) — concluído e pendente.
- [Jira (AQuA-JOGOS)](https://edufelizardo.atlassian.net/jira/software/projects/JOGOS) — épicos e
  histórias em nível mais alto, espelhando o roadmap do GitHub.
