# Hardware e aquisição

## Estratégia incremental

### Fase 1 — protótipo econômico

Começar com webcam USB adaptável, em 30 ou 60 FPS, para validar montagem, iluminação, foco, captura, timestamps, detecção da pupila, calibração e fluxo experimental. A câmera deve ser avaliada na resolução e no formato efetivamente usados; FPS anunciado não garante taxa sustentada.

### Fase 2 — câmera especializada

Avaliar sensores monocromáticos, sensíveis a NIR, preferencialmente com global shutter, controle manual de exposição/ganho e interface estável. Câmeras de alta velocidade podem exigir redução de resolução e maior largura de banda.

## Métricas de validação

- FPS efetivamente recebido e distribuição dos intervalos entre quadros.
- Quadros perdidos e latência de processamento.
- Resolução espacial da pupila e estabilidade da segmentação.
- Erro e precisão da estimativa do olhar após calibração.
- Repetibilidade entre sessões e participantes.
- Sincronização entre câmera, estímulo e eventos.

## Observação

30/60 FPS podem ser suficientes para prototipagem e algumas métricas exploratórias, mas sua adequação para análise fina de sacadas e eventos rápidos deve ser demonstrada. Não presumir que maior FPS, sozinho, melhora a validade do experimento.
