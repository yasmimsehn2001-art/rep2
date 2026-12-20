# projeto2

Projeto web em Next.js, preparado para ser desenvolvido com o Claude Code. O conteúdo do site ainda não foi definido.

## Tecnologias

- [Next.js](https://nextjs.org) 16.5, com App Router e Turbopack
- [React](https://react.dev) 19.3
- [TypeScript](https://www.typescriptlang.org) 5
- [Tailwind CSS](https://tailwindcss.com) 4
- ESLint

## Como rodar

É preciso ter o [Node.js](https://nodejs.org) instalado.

```bash
npm install
npm run dev
```

Depois, abra [http://localhost:3000](http://localhost:3000) no navegador. A página inicial fica em `src/app/page.tsx` e se atualiza sozinha quando o arquivo é salvo.

| Comando         | O que faz                                      |
| --------------- | ---------------------------------------------- |
| `npm run dev`   | Inicia o servidor de desenvolvimento           |
| `npm run build` | Gera a versão de produção                      |
| `npm start`     | Roda a versão de produção (depois do build)    |
| `npm run lint`  | Verifica o código com o ESLint                 |

## Estrutura

```
src/app/          páginas e layout (App Router)
public/           imagens e arquivos estáticos
.agents/skills/   skills do Claude Code instaladas no projeto
.claude/          skills e regras lidas pelo Claude Code
.mcp.json         servidores MCP do projeto (Context7)
rules-global.md   regras de organização do código
```

## Claude Code

O projeto já vem configurado com:

- **Skills:**
  - `frontend-design`: orientações de design visual
  - `vercel-react-best-practices`: boas práticas de performance em React e Next.js
  - `web-design-guidelines`: revisão de acessibilidade e de usabilidade
  - `context7-mcp`: consulta à documentação atualizada das bibliotecas
- **Context7:** servidor MCP que busca a documentação atual das bibliotecas. Na primeira vez, é preciso fazer login: digite `/mcp` no Claude Code, escolha `context7` e clique em **Authenticate**.
- **Regras:** o `rules-global.md` define como organizar pastas, componentes e o acesso a dados.

As skills instaladas estão registradas no `skills-lock.json`.
