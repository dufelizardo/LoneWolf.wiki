# Arquitetura

Visão geral amigável — para o raciocínio completo por trás de cada decisão, contexto e trade-offs
considerados, ver os [ADRs](https://github.com/dufelizardo/LoneWolf/tree/main/docs/adr).

## Stack

| Componente | Stack |
|---|---|
| `app/` (frontend) | React 19 + TypeScript + Vite, servido por Nginx em produção |
| `api/` (save na nuvem) | Node.js + Express |
| Banco | PostgreSQL 16 (uma tabela: `saves(code, chart JSONB, updated_at)`) |
| Deploy | Docker → `ghcr.io` → Kubernetes (K3s) via GitOps (ArgoCD) |

## Estrutura de pastas

```
kai/<bookId>/en/xhtml/lw/<code>/   conteúdo bruto do Project Aon (XHTML), por livro
app/src/data/books.ts              registro de livros — fonte da verdade de quais livros existem
app/src/data/sections.<id>.json    conteúdo já parseado (gerado, não editar à mão)
app/src/engine/                    motor de jogo puro (ActionChart, combate, disciplinas, equipamento)
app/src/screens/                   telas (seleção de livro, criação de personagem, jogo, game over)
app/src/components/                Ficha de Aventura, lista de escolhas, modal de combate
api/src/                           API de save na nuvem
k8s/base/                          manifests do Kubernetes (Deployments, Services, Ingress)
docs/adr/                          Architecture Decision Records
```

## Pipeline de conteúdo

O jogo não edita o conteúdo do Project Aon manualmente. Um script (`app/scripts/parseContent.ts`)
lê o XHTML de cada livro registrado em `books.ts` e gera `sections.<id>.json` com:

- texto de cada seção, combates, escolhas e destinos;
- flags `isDeadEnd` / `isEnding` (fim de jogo) e `randomNumberBranch` (decisão por número aleatório);
- ilustrações copiadas para `app/public/illustrations/<id>/`, namespaced por livro pra não colidir
  nomes repetidos entre livros (ex: `sword.png` existe em todos os livros, com arte diferente).

Rodar `npm run parse-content` (dentro de `app/`) sempre que adicionar ou mudar o conteúdo bruto de
um livro. `npm run verify-content` confere a integridade do resultado (contagem de seções, destinos
inválidos, etc.).

## Adicionar um livro novo

1. Soltar o conteúdo bruto em `kai/<id>/en/xhtml/lw/<code>/`.
2. Adicionar uma entrada em `app/src/data/books.ts` (`id`, `code`, `title`, `order`,
   `equipmentMode`, `finalSection`).
3. Configurar o equipamento inicial do livro em `app/src/engine/bookEquipment.ts`.
4. Adicionar o import + entrada no mapa `SECTIONS_BY_BOOK` em `app/src/screens/GameScreen.tsx`
   (único ponto manual restante — ver [issue #25](https://github.com/dufelizardo/LoneWolf/issues/25)).
5. Rodar `npm run parse-content` + `npm run verify-content`.
6. Escrever/estender testes em `app/tests/engine/`.

Nenhuma mudança no parser nem no motor de combate/disciplinas costuma ser necessária — só quando o
livro introduz uma regra genuinamente nova (ex: o Livro 3 desabilita a isenção de Refeição da
Disciplina Hunting).

## Deploy (GitOps, sem SSH)

`main` é a branch de produção. Todo push nela dispara `publish-image.yml`: builda as imagens
Docker, publica em `ghcr.io/dufelizardo/lonewolf` e `lonewolf-api`, e um job `pin-manifests` atualiza
os manifests do Kubernetes pra apontar pra tag `:<sha>` daquele build específico, commitando essa
mudança de volta em `main`. O ArgoCD, rodando no home-lab K3s, detecta essa mudança de manifest e
sincroniza sozinho — nenhuma credencial de SSH ou deploy manual envolvida.

Contribuições passam por `developer` → Pull Request → `main`: `ci.yml` roda os testes em toda PR, e
`auto-merge.yml` mergeia automaticamente assim que os checks passam.

## Rodando localmente

```bash
cd app && npm install && npm run dev     # frontend em http://localhost:5173
cd api && npm install && npm run dev     # API em http://localhost:3000
```

A API espera um Postgres acessível via as variáveis `PGHOST`/`PGPORT`/`PGUSER`/`PGPASSWORD`/`PGDATABASE`
(default: `localhost:5432`, usuário/senha/banco `lonewolf`) — sem um Postgres local, a API sobe mas
os endpoints de save na nuvem falham; o resto do jogo (Livros, Ficha de Aventura, save local) funciona
normalmente só com o frontend.
