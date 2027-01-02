# Live-config do Café Mimo

Esta pasta contém a configuração remota mínima do app standalone. Ela é empacotada no app como fallback e copiada pela workflow para o caminho público `assets/live-config/` da build web.

## Estado atual

`manifest.json` não contém mundos: campanha, mapa e seeds de fases do Harvest Tile não fazem parte do Café Mimo. O nó existe apenas para manter o pipeline de boot/remote-config compatível.

Nós relevantes hoje:

- `interstitial.enabled: false` — interstitial desligado até decisão de monetização;
- `infiniteLivesAd.enabled: false` — vidas infinitas são metajogo legado e não fazem parte do loop atual;
- `notifications.reengageEnabled: true` — lembretes de retorno podem seguir ativos onde houver backend.

Economia e loja caem no fallback embutido (`EconomyTable.fallback`/`ShopTable.fallback`) enquanto a configuração remota própria do Café Mimo não é desenhada.

## Deploy

A workflow web copia esta pasta para `build/web/assets/live-config/`. O app busca a versão remota em:

`https://raw.githubusercontent.com/atenciolabs/cafe-mimo/gh-pages/assets/live-config/`

Se novos nós forem adicionados, valide JSON inválido/ausente como fallback e documente aqui o contrato.
