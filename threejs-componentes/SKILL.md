---
name: threejs-componentes
description: >-
  Desenha e implementa componentes web 3D reutilizáveis com Three.js: hero, cards, cápsulas,
  materiais de vidro, mapas de sistemas e cenas guiadas por rolagem, com identidade visual, HTML
  acessível e orçamento de GPU. Decide primeiro se o efeito pede CSS, mídia ou cena 3D. Use para
  "componente three.js", "botão de vidro", "hero 3D", "card interativo", "mapa de sistemas 3D" ou
  "cena no scroll". NÃO use para produzir ou renderizar vídeo (`producao-de-video`), peça estática
  (`infograficos`) ou diagnóstico isolado de memória e GPU (`threejs-performance`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`) e pelo `marca.json` (`MARCA_CONFIG`). Campos que ela usa: `marca.nome`, `marca.config_visual`, `canais.cms`, `publico.nivel`, `operacao.repositorio_ativos`, `operacao.aprovacao`, `operacao.regras_do_projeto`. Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Componentes 3D para web — função antes de volume

Um componente 3D só se justifica quando o volume, a luz ou a interação carregam informação que o
CSS e a mídia não carregam. Na maior parte dos pedidos de "efeito 3D", um gradiente, uma sombra
e um vídeo curto resolvem com menos custo, menos risco e melhor acessibilidade. Esta skill decide
o meio, desenha o componente e coordena as skills técnicas de Three.js. Ela não ensina a API.

## 1. Decida o meio antes de abrir o Three.js

| O componente precisa de… | Meio | Por quê |
| --- | --- | --- |
| profundidade sugerida, brilho, borda luminosa, inclinação no hover | **CSS** (transform, gradiente, `backdrop-filter`) | custo quase zero, funciona sem GPU dedicada |
| movimento rico e sempre igual, sem interação | **mídia** (vídeo curto em loop, imagem) | renderizado uma vez, reproduzido em qualquer aparelho |
| objeto que a pessoa gira, escolhe ou explora; luz e refração reais; mapa navegável | **cena 3D** | o volume é a informação |

Registre a escolha numa frase no entregável. Pedido de "3D" que cai nas duas primeiras linhas
recebe a alternativa e a justificativa; se a pessoa mantiver o 3D, siga.

## 2. Contrato do componente

Antes do código, feche:

1. **Função:** o que a pessoa entende ou faz com ele. Decoração pura não pede cena.
2. **Conteúdo e ações no HTML.** Título, texto, botões e valores vivem no DOM; o canvas é camada.
   Nenhuma ação existe só dentro da cena.
3. **Identidade:** cor, fonte, raio e brilho vêm da fonte de identidade do projeto, por token.
   Hex inventado é defeito.
4. **Estados:** carregando, pronto, interação (hover, foco, toque, arraste), erro de asset,
   **sem WebGL**, **movimento reduzido**, fora da viewport (pausado).
5. **Orçamento:** dispositivo-alvo mais fraco, pixel ratio máximo, número de objetos e texturas,
   peso total dos assets.
6. **Integração:** onde o componente vive (página, widget de CMS, app), quem é dono do renderer e
   como ele é montado e desmontado.

## 3. Tipos de componente

| Tipo | Núcleo | Skills técnicas que costumam entrar |
| --- | --- | --- |
| Hero 3D | um objeto dominante, luz de assinatura, texto no DOM por cima | `threejs-scene`, `threejs-lighting`, `threejs-materials` |
| Card interativo | inclinação ou profundidade sob o ponteiro, conteúdo HTML | normalmente **CSS**; cena só se o card mostra um objeto |
| Cápsula / botão de vidro | volume arredondado com refração e borda luminosa | `threejs-materials` (transmissão), `threejs-interaction` |
| Material de vidro | painel ou objeto translúcido sobre fundo vivo | `threejs-materials`, `threejs-performance` |
| Mapa de sistemas | nós e ligações navegáveis, rótulos legíveis | `threejs-geometry` (instâncias), `threejs-interaction` |
| Cena guiada por rolagem | câmera ou objeto avançando com o scroll | `gsap-scrolltrigger`, `threejs-scene` |

Receitas por tipo, com o esqueleto de código: [`references/receitas.md`](references/receitas.md).
Bento, vidro localizado, feedback e entrada de cards em CSS:
[`references/interfaces-e-movimento.md`](references/interfaces-e-movimento.md).

## 4. Regras que não se negociam

- **Um renderer por página**, criado e destruído pelo componente que o possui. Ao desmontar:
  `setAnimationLoop(null)`, `dispose()` de geometrias, materiais, texturas e renderer.
- **Pixel ratio limitado** (`Math.min(devicePixelRatio, 2)`) e render pausado fora da viewport
  (`IntersectionObserver`) e com a aba oculta (`visibilitychange`).
- **`prefers-reduced-motion`** remove rotação automática, parallax e viagem de câmera; o estado
  estático continua completo.
- **Fallback sem WebGL** em HTML: imagem estática ou versão CSS com o mesmo conteúdo e as mesmas
  ações.
- **Teclado:** foco visível, ordem lógica, alternativa a arrastar (botões de girar, zerar,
  escolher) e saída de qualquer captura de interação.
- **Contraste e legibilidade** do texto sobre a cena em todos os estados, inclusive no quadro mais
  claro da animação.
- **Nada de flash:** no máximo um clarão por cena e nunca mais de 3 trocas claro↔escuro por segundo.
- **Versões fixas:** importe a versão do Three.js já usada no projeto; não troque de versão nem
  adicione Fiber/Drei sem pedido.

## 5. Validação — o que conta como pronto

Pronto é **visto**, não presumido. Para cada estado do contrato: captura renderizada no navegador
(desktop e 375 px), teste sem WebGL, teste com movimento reduzido, navegação só por teclado e
medição de quadros no aparelho-alvo. O roteiro completo e o esqueleto de ciclo de vida estão em
[`references/integracao-e-validacao.md`](references/integracao-e-validacao.md). Estado não
testado aparece como não testado no entregável.

**Entregável:** escolha do meio com justificativa · componente com código e exemplo de uso ·
tokens de origem · fallback · lista dos estados com a evidência de cada um · pendências.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| campos do projeto, onde o componente vive, tokens, movimento e segurança | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |
| como montar hero, vidro, cápsula, mapa ou cena de rolagem | [`references/receitas.md`](references/receitas.md) |
| bento, vidro localizado, feedback e entrada em CSS | [`references/interfaces-e-movimento.md`](references/interfaces-e-movimento.md) |
| ciclo de vida, fallback e roteiro de testes | [`references/integracao-e-validacao.md`](references/integracao-e-validacao.md) |
| quais skills técnicas e documentações consultar | [`references/referencias-e-curadoria.md`](references/referencias-e-curadoria.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| integrar o componente numa ferramenta web publicada | `ferramentas-html` |
| decisão de cor, fonte ou componente da marca que não está documentada | `identidade-de-marca` |
| componente de layout para vídeo ou peça estática | `componentes-visuais-layout` |
| o destino ser um vídeo renderizado | `producao-de-video` |
| cena, geometria, material, luz, asset, shader, interação, Fiber, acessibilidade ou desempenho | `threejs-scene`, `threejs-geometry`, `threejs-materials`, `threejs-lighting`, `threejs-assets`, `threejs-shaders`, `threejs-interaction`, `threejs-r3f`, `threejs-accessibility`, `threejs-performance` |
| efeitos gráficos ambiciosos (bloom, campos procedurais, espaço) | `threejs-skill-router` |
| conferir os estados renderizados | `threejs-visual-validation` |
| timeline de rolagem | `gsap-scrolltrigger` |

## Guard-rails

Desenhar, prototipar e testar localmente: livre. Publicar em página, trocar versão de widget ou
limpar cache: pergunte antes, pelo fluxo de publicação da ferramenta. Asset de terceiro só com
licença conferida.
