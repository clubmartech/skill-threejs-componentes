# Interface — threejs-componentes

**Quando entra:** Desenha e implementa componentes web 3D reutilizáveis com Three.js: hero, cards, cápsulas, materiais de vidro, mapas de sistemas e cenas guiadas por rolagem, com identidade visual, HTML acessível e orçamento de GPU. Decide primeiro se o efeito pede CSS, mídia ou cena 3D. Use para "componente three.js", "botão de vidro", "hero 3D", "card interativo", "mapa de sistemas 3D" ou "cena no scroll". NÃO use para produzir ou renderizar vídeo (`producao-de-video`), peça estática (`infograficos`) ou diagnóstico isolado de memória e GPU (`threejs-performance`).

**Recebe:** função do componente, conteúdo, identidade, referência, ambiente existente, interação e dispositivos

**Entrega:** componente reutilizável com função e identidade justificadas, código/exemplo de uso, fallback e evidência visual dos checks executados

**Fronteira:** Coordena componentes de interface web e a escolha entre CSS, mídia e cena 3D. Valores e fatos vêm das fontes atuais; não redefine marca, impõe stack, duplica métodos técnicos nem autoriza publicação. Produção do asset de vídeo usa sua cadeia própria; reprodução web segue o contrato de mídia.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Escrita e linguagem** — `../roteador-de-skills/references/interfaces/linguagem.md`. Quando houver texto destinado a um público ou pessoa que assina.
- **Imagem e componentes visuais** — `../roteador-de-skills/references/interfaces/imagens.md`. Quando houver capa, fotografia, infográfico, carrossel ou visual de apoio.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Formatos e documentos** — `../roteador-de-skills/references/interfaces/formatos.md`. Ao escolher o artefato, o canal e o executor de documento ou peça.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se o componente exigir cena, câmera e resize com ownership de renderer → threejs-scene** (`externa:threejs-scene`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-scene/SKILL.md`.
- **Se o componente exigir geometria e instâncias com IDs e bounds coerentes → threejs-geometry** (`externa:threejs-geometry`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-geometry/SKILL.md`.
- **Se o componente exigir materiais e transparência com cor e custo conferidos → threejs-materials** (`externa:threejs-materials`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-materials/SKILL.md`.
- **Se o componente exigir luz e ambiente que revelam o volume com sombras justificadas → threejs-lighting** (`externa:threejs-lighting`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-lighting/SKILL.md`.
- **Se o componente exigir assets com licença, cache, loaders e falha controlada → threejs-assets** (`externa:threejs-assets`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-assets/SKILL.md`.
- **Se o componente exigir shader compatível com backend e fallback → threejs-shaders** (`externa:threejs-shaders`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-shaders/SKILL.md`.
- **Se o componente exigir picking e controles DOM sincronizados → threejs-interaction** (`externa:threejs-interaction`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-interaction/SKILL.md`.
- **Se o componente exigir integração Fiber/Drei com lifecycle e peer dependencies conferidos → threejs-r3f** (`externa:threejs-r3f`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-r3f/SKILL.md`.
- **Se o componente exigir medição de custo e recursos com dispositivo, método e limites → threejs-performance** (`externa:threejs-performance`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-performance/SKILL.md`.
- **Ao conferir os estados renderizados → threejs-visual-validation** (`externa:threejs-visual-validation`). Entregue: contrato visual, código ou receita, fontes, estados, restrições e autorização preservados. Localização: `../threejs-visual-validation/SKILL.md`.
- **Ao integrar o componente em ferramenta web → ferramentas-html** (`propria:ferramentas-html`). Entregue: contrato visual, código ou receita, fontes, estados, restrições e autorização preservados. Localização: `../ferramentas-html/SKILL.md`.
- **Se faltar decisão material de identidade → identidade-de-marca** (`propria:identidade-de-marca`). Entregue: contrato visual, código ou receita, fontes, estados, restrições e autorização preservados. Localização: `../identidade-de-marca/SKILL.md`.
- **Se a cena usar timeline de rolagem existente → gsap-scrolltrigger** (`externa:gsap-scrolltrigger`). Entregue: contrato visual, código ou receita, fontes, estados, restrições e autorização preservados. Localização: `../gsap-scrolltrigger/SKILL.md`.
- **Se o destino for um vídeo renderizado → producao-de-video** (`propria:producao-de-video`). Entregue: contrato visual, código ou receita, fontes, estados, restrições e autorização preservados. Localização: `../producao-de-video/SKILL.md`.
- **Se o componente exigir ações e conteúdo acessíveis, movimento reduzido e fallback → threejs-accessibility** (`externa:threejs-accessibility`). Entregue: briefing, versões, tokens de origem, código, ownership, estados e defeito técnico identificado. Localização: `../threejs-accessibility/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir função, identidade na fonte atual, HTML equivalente, layout renderizado, estados, movimento reduzido, falhas e ownership; declarar limites de hardware e testes.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
