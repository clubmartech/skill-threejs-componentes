# threejs-componentes

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Design e visual**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Desenha e implementa componentes web 3D reutilizáveis com Three.js: hero, cards, cápsulas, materiais de vidro, mapas de sistemas e cenas guiadas por rolagem, com identidade visual, HTML acessível e orçamento de GPU. Decide primeiro se o efeito pede CSS, mídia ou cena 3D.

**Quando usar.** Use para "componente three.js", "botão de vidro", "hero 3D", "card interativo", "mapa de sistemas 3D" ou "cena no scroll".

**Quando não usar.** NÃO use para produzir ou renderizar vídeo (`producao-de-video`), peça estática (`infograficos`) ou diagnóstico isolado de memória e GPU (`threejs-performance`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Descreva o componente 3D ou de interface animada e onde ele vai ficar (hero, cartão, fundo).
2. A skill fecha o contrato do componente (função, luz, material, movimento, fallback) antes de escrever código.
3. Implemente na versão do Three.js instalada no projeto e valide desempenho e acessibilidade.
4. Teste sem GPU dedicada e com movimento reduzido; registre a licença de qualquer asset de terceiros.

## Exemplo

**Pedido ao agente:**

> Quero um cartão de produto 3D girando devagar para a página de uma marca de relógios em Milão, com fundo sólido alternativo em celulares fracos.

**O que você recebe:**

Contrato do componente (modelo, iluminação de três pontos, material metálico, rotação lenta pausável), código com carregamento sob demanda, fallback de imagem estática quando faltar WebGL ou houver preferência por menos movimento, e checklist de desempenho e acessibilidade.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  integracao-e-validacao.md
  interface.md
  interfaces-e-movimento.md
  receitas.md
  referencias-e-curadoria.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.config_visual` | caminho do `marca.json` (paleta, fontes, logo) |
| `canais.cms` | ex.: WordPress, Webflow, Ghost, Shopify, site estático |
| `publico.nivel` | iniciante, intermediário, avançado |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `operacao.aprovacao` | quem aprova antes de publicar |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Identidade visual (`marca.json`)

Os scripts e modelos visuais leem cores, fontes e logo do `marca.json` (caminho em `MARCA_CONFIG`; padrão
`marca.json` na raiz do projeto). Sem ele, usam uma paleta neutra e avisam. Partida: `marca.exemplo.json`
deste repositório. Para criar a identidade do zero, use a skill
[`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca).

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-threejs-componentes
cd skill-threejs-componentes
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `threejs-componentes` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`componentes-visuais-layout`](https://github.com/clubmartech/skill-componentes-visuais-layout)
- [`ferramentas-html`](https://github.com/clubmartech/skill-ferramentas-html)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`infograficos`](https://github.com/clubmartech/skill-infograficos)
- [`producao-de-video`](https://github.com/clubmartech/skill-producao-de-video)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)

Complementares de terceiros, opcionais (se instaladas, a skill aproveita): `gsap-scrolltrigger`, `threejs-accessibility`, `threejs-assets`, `threejs-geometry`, `threejs-interaction`, `threejs-lighting`, `threejs-materials`, `threejs-performance`, `threejs-r3f`, `threejs-scene`, `threejs-shaders`, `threejs-visual-validation`.

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
