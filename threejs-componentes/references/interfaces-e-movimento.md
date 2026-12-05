# Interfaces e movimento sem cena 3D

Padrões de interface que parecem "3D" ou "vidro", mas são resolvidos com HTML e CSS. Use-os antes
de propor cena. Aplique sempre sobre o runtime e os tokens existentes do projeto; não crie um
sistema de estilos paralelo.

## Bento

- Grade de células com tamanhos diferentes, uma célula dominante que carrega a mensagem principal.
- `display: grid` com áreas nomeadas; no celular, uma coluna na ordem de leitura.
- Cada célula tem uma função (dado, ação, exemplo). Célula vazia ou decorativa é corte.
- Cards acompanham a quantidade de conteúdo: célula grande com pouco texto é defeito.

## Vidro localizado

- Vidro só onde há algo atrás para desfocar: sobre foto, gradiente ou textura da marca.
- `backdrop-filter: blur(12–20px)` + fundo translúcido + borda 1px translúcida + realce em
  gradiente na borda superior.
- Sempre com fallback de fundo sólido (`@supports not (backdrop-filter: blur(1px))`).
- Contraste do texto conferido sobre o pior trecho do fundo.

## Feedback

- Toda ação responde em até 100 ms: estado de pressionado, carregando, sucesso ou erro.
- Use os avisos do runtime do projeto (toast, aviso modal), nunca `alert`.
- Erro diz o que aconteceu e o que fazer; sucesso aponta o próximo passo.

## Entrada de cards

- Entrada em sequência (stagger) curta: sobe alguns pixels + opacidade, 0,25–0,5 s por item.
- Só na primeira aparição; rolagem de volta não repete a animação.
- Movimento reduzido: aparece direto, sem deslocamento.
- No máximo dois elementos animando ao mesmo tempo na área visível.

## Cards com movimento

- Hover: elevação (sombra + `translateY(-2px)`) ou inclinação limitada; foco de teclado recebe o
  mesmo realce.
- Nada de movimento contínuo em card de conteúdo; distrai a leitura.
