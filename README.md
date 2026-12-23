# Linha JF — novo front (protótipo estático)

Protótipo estático da tela principal logada do novo front do Linha JF,
construído para espelhar o layout aprovado da v1
(https://onibus.inprofessor.com.br), como etapa de validação visual antes
da reconstrução definitiva na tecnologia do BR05 v2
(React / TanStack / Tailwind).

## O que tem aqui

- `index.html` — página única, responsiva (celular primeiro): o mapa é
  **OpenStreetMap real via Leaflet** (CDN unpkg, tiles
  `tile.openstreetmap.org`), centrado em Juiz de Fora (Santa Cecília),
  com marcadores dos ônibus e da parada favorita; tema claro/escuro
  alternável, painel Trajeto sobre o mapa, popups de parada e de conta.
- Ícones: **Phosphor Icons** (MIT) no peso **fill**, via CDN unpkg
  (`@phosphor-icons/web@2.1.1`) — pictogramas sólidos, geométricos e
  monocromáticos, no estilo visual do Uber. Nada de emoji na interface.
- As posições dos marcadores e todos os dados exibidos (linhas, paradas,
  horários, tempos, códigos de veículo) continuam sendo **dados de
  exemplo**, apenas para validação visual — o mapa em si é real.

## Regras deste protótipo

- Nada aqui está em produção: sem backend, sem deploy.
- A subida para a VM acontece **somente após a aprovação do dono**,
  seguindo o ciclo: protótipo → validação no aparelho → construção na
  stack definitiva espelhando este layout aprovado.
- A v1 segue no ar, intocada, até a nova versão estar validada.
