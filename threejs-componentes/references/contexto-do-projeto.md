# Contexto do projeto — campos que esta skill usa

Esta skill se adapta ao seu projeto pelo `CONTEXTO-DO-PROJETO.md` (ou o caminho em `CONTEXTO_PROJETO`) e pelo `marca.json` (`MARCA_CONFIG`).

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
|---|---|---|---|
| `marca.nome` | Rótulos e `aria-label` do componente | Empresa Exemplo | recomendado |
| `marca.config_visual` | Cores, fonte e gradiente do componente (tokens) | `./marca.json` | sim |
| `canais.cms` | Onde o componente vai viver (WordPress, Webflow, Shopify, site estático, app) e como carregar script | Webflow | sim |
| `publico.nivel` | Perfil de dispositivo esperado (orçamento de GPU, conexão) | usuários em celulares intermediários | recomendado |
| `operacao.repositorio_ativos` | Onde ficam modelos 3D, texturas e HDRI com licença (`ATIVOS_DIR`) | `./ativos/3d` | opcional |
| `operacao.aprovacao` | Quem aprova publicar em página ou trocar versão de widget | o time de produto | sim |
| `operacao.regras_do_projeto` | Contrato de widget/runtime do projeto, se houver | `docs/widgets.md` | opcional |

## Onde o componente vai viver

Identifique o destino antes de desenhar e siga o contrato dele:

- **Widget/ferramenta embutida** em páginas de um CMS: costuma ser um **fragmento** (sem `<!DOCTYPE>`, `<html>`, `<head>`, `<body>` nem `<h1>`), com CSS escopado por um seletor único do widget (ex.: `#widget-<slug>`), tokens vindos de variáveis CSS do projeto, avisos pelo mecanismo do runtime (nunca `alert`) e um evento de entrega quando o resultado aparece. Se o projeto tem um runtime e regras de widget, elas vêm de `operacao.regras_do_projeto` e da skill `ferramentas-html`.
- **Página ou template** (Elementor, Webflow, Shopify, site estático): skill de operação do seu CMS (ex.: `site-wordpress`). Publicação e troca de versão só com aprovação.
- **App**: siga o gerenciador de pacotes e o bundler do app; versão do Three.js fixa.
- **Three.js já presente?** Verifique no repositório se alguma ferramenta ou o runtime compartilhado já carrega Three.js. Se não, o primeiro componente define a versão e a forma de carga (módulo ES com versão fixa) e registra a decisão no relatório de publicação.

## Identidade — valores de origem

Todos os valores vêm do `marca.json` e do guia de marca (skill `identidade-de-marca`); nunca fixe hex no código do componente.

| Uso no componente | Valor (campo) |
| --- | --- |
| fundo | preto ou branco puro (ou o fundo definido em `cores.fundo`) — nunca cinza inventado |
| cor da marca, brilho, linhas de ligação | `cores.primaria`; claro e escuro derivados dela |
| gradiente | o do guia de marca, se houver |
| cor de tema (módulo, categoria, disciplina) | a do tema, fixa; a primária para o que é da marca |
| botão de marca | conforme o guia (fundo, contorno, raio, peso do texto) |
| fonte | `fontes.texto` / `fontes.titulo`; sem emoji, salvo regra do guia |

Mapa de sistemas: nós em círculo com a cor do tema e tags nas arestas.

## Movimento e segurança

- Easing e durações de referência: entrada `expo.out`/`power3.out`, saída `power3.in`; durações de 0,25 s, 0,5 s e 1,0 s. Overshoot só em logo, pill e botão.
- Fotossensibilidade: nunca mais de 3 trocas preto↔branco por segundo; um clarão por cena.

## Skills técnicas relacionadas

As `threejs-*` de fundamentos (`scene`, `geometry`, `materials`, `lighting`, `assets`, `shaders`, `interaction`, `r3f`, `accessibility`, `performance`) são skills irmãs da suíte. As gráficas avançadas (`threejs-bloom`, `threejs-procedural-*`, `threejs-visual-validation`, `threejs-skill-router`) servem a efeito, não a componente de interface.

## Sem o campo

- **Sem `marca.json`**: use tokens neutros (primária `#2563EB`, fundo branco/preto, fonte do sistema) e avise; ofereça criar a identidade.
- **Sem `canais.cms`**: pergunte onde o componente vai viver antes de definir forma de carga e escopo de CSS.
- **Sem `operacao.aprovacao`**: prototipe e teste localmente; não publique.
