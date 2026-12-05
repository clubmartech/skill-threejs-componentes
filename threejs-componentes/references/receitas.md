# Receitas por tipo de componente

Cada receita parte do contrato do `SKILL.md` (função, conteúdo no HTML, tokens, estados,
orçamento). Os trechos são esqueletos para adaptar à versão do Three.js instalada no projeto;
confira a assinatura na documentação da versão antes de usar.

## Estrutura comum

```html
<section class="c3d" aria-labelledby="c3d-titulo">
  <h3 id="c3d-titulo">Título no DOM</h3>
  <p>Texto e ações no DOM.</p>
  <button type="button" class="c3d-acao">Ação real</button>
  <div class="c3d-palco" aria-hidden="true"><!-- canvas entra aqui --></div>
  <img class="c3d-fallback" src="…" alt="Descrição equivalente" hidden>
</section>
```

- O palco é decorativo (`aria-hidden`) quando o conteúdo já está no DOM. Se a cena carrega
  informação própria (mapa, configurador), exponha a mesma informação em lista ou tabela HTML.
- O fallback aparece quando WebGL falha ou o asset não carrega.

## Hero 3D

- **Núcleo:** um objeto dominante, uma luz de assinatura, fundo preto ou branco.
- **Câmera fixa ou quase fixa**; o movimento é do objeto, lento (rotação de poucos graus por
  segundo) e some com movimento reduzido.
- **Texto no DOM sobre o palco**, com contraste conferido no quadro mais claro.
- **Orçamento:** um modelo leve (geometria primitiva ou GLB comprimido), sem sombra em tempo real
  se a luz não depende dela.

## Cápsula / botão de vidro

- O botão é um `<button>` real. O volume 3D fica atrás, com o mesmo tamanho e raio.
- Material com transmissão (`MeshPhysicalMaterial`: `transmission`, `thickness`, `roughness`,
  `ior`) precisa de algo atrás para refratar: um fundo com cor ou textura de marca, não preto
  chapado.
- Hover e foco mudam a mesma propriedade (brilho da borda, leve escala) e respeitam o foco
  visível do teclado.
- **Alternativa CSS** quase sempre suficiente: `backdrop-filter: blur()` + borda 1px translúcida
  + gradiente de realce. Prefira-a quando houver mais de um botão na tela.

## Material de vidro (painel)

- Transmissão é cara: limite a um painel por cena e reduza a resolução de render no celular.
- Sem WebGL ou com orçamento baixo, troque por `backdrop-filter` com a mesma borda e o mesmo
  realce.

## Card interativo

- Inclinação sob o ponteiro com `transform: perspective() rotateX() rotateY()` em CSS resolve a
  maioria dos casos. Limite o ângulo (±8°) e zere com movimento reduzido.
- Cena 3D só quando o card mostra um objeto que a pessoa precisa ver por outro ângulo.

## Mapa de sistemas

- Nós como instâncias (`InstancedMesh`) com a cor do tema; ligações como linhas com a cor da
  marca; rótulos em HTML posicionados pela projeção do nó, não texto renderizado na cena.
- Picking por raycaster; cada nó tem equivalente em lista HTML com o mesmo estado de seleção.
- Teclado: setas ou Tab percorrem os nós da lista; a seleção atualiza a cena.
- Acima de algumas centenas de nós, meça antes de prometer fluidez no celular.

## Cena guiada por rolagem

- A rolagem controla **um** parâmetro principal (posição da câmera ou progresso do objeto),
  ligado por timeline (`gsap-scrolltrigger`), nunca por leitura de `scroll` a cada quadro.
- O conteúdo de cada etapa vive em seções HTML normais; a cena acompanha.
- Movimento reduzido: troca a transição contínua por estados estáticos por seção.
- Teste rolagem rápida, volta para cima e redimensionamento no meio da timeline.
