# Integração e validação

## Ciclo de vida — esqueleto

```js
// Um componente = um renderer. Monta, anima só quando visível, desmonta limpo.
export function montarComponente3D(palco, { reduzirMovimento }) {
  let renderer;
  try {
    renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
  } catch (erro) {
    return mostrarFallback(palco, erro);           // sem WebGL: HTML equivalente
  }
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  palco.appendChild(renderer.domElement);

  const cena = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(35, 1, 0.1, 100);
  // … objetos, materiais e luz a partir dos tokens de identidade …

  const ajustar = () => {
    const { clientWidth: w, clientHeight: h } = palco;
    renderer.setSize(w, h, false);
    camera.aspect = w / h;
    camera.updateProjectionMatrix();
  };
  const redimensionar = new ResizeObserver(ajustar);
  redimensionar.observe(palco);
  ajustar();

  const quadro = () => { /* atualiza só se !reduzirMovimento */ renderer.render(cena, camera); };
  const visivel = new IntersectionObserver(([e]) =>
    renderer.setAnimationLoop(e.isIntersecting && !document.hidden ? quadro : null));
  visivel.observe(palco);

  return function desmontar() {
    renderer.setAnimationLoop(null);
    visivel.disconnect();
    redimensionar.disconnect();
    cena.traverse((o) => {
      o.geometry?.dispose();
      [].concat(o.material || []).forEach((m) => {
        Object.values(m).forEach((v) => v?.isTexture && v.dispose());
        m.dispose();
      });
    });
    renderer.dispose();
    renderer.domElement.remove();
  };
}
```

- `reduzirMovimento` vem de `matchMedia('(prefers-reduced-motion: reduce)')`, com escuta para
  mudança da preferência.
- `visibilitychange` também pausa o loop quando a aba fica oculta.
- Em widget de CMS, o componente monta quando o container existe e desmonta antes de qualquer
  remontagem; nunca dois renderers no mesmo palco.

## Roteiro de testes

| Teste | Como | Evidência |
| --- | --- | --- |
| Estados visuais | captura no navegador de cada estado do contrato | imagens por estado |
| Celular | viewport 375 px, toque e rolagem | captura + nota de fluidez |
| Sem WebGL | desligar WebGL no navegador ou forçar a falha | captura do fallback com o mesmo conteúdo |
| Movimento reduzido | emular `prefers-reduced-motion: reduce` | captura sem animação, conteúdo completo |
| Teclado | só Tab, Enter, Espaço, setas e Esc | lista do percurso e do foco visível |
| Desempenho | quadros por segundo e tempo de quadro no aparelho-alvo; memória após desmontar e remontar | números com aparelho, navegador e método |
| Console | sem erro nem aviso novo | captura ou log |

Teste que não pôde rodar entra no entregável como **não testado**, com o motivo.
