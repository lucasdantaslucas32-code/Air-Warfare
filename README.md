# AIR WARFARE ✈️

Jogo 3D de combate aéreo para celular e computador, direto no navegador — sem instalar nada.

Pilote caças modernos (F-16, Rafale, Eurofighter Typhoon, Su-35, F-35 e mais), cumpra as missões da campanha, sobreviva às ondas do modo Sobrevivência ou voe livre pela cidade, montanhas e oceano.

## Como jogar

- **Celular:** joystick virtual para pilotar, botões na tela para acelerar, atirar, lançar míssil e soltar flares.
- **Computador:** setas/WASD para pilotar, Shift para acelerar, Espaço para atirar, M para míssil, F para flares, C para trocar a câmera.
- Trave nos inimigos para lançar mísseis guiados, pouse na pista para reparar e reabastecer.
- Ganhe moedas e XP, desbloqueie caças novos e melhore motor, blindagem e armas no hangar.

O progresso (moedas, caças, melhorias, conquistas) e as configurações de gráficos e sons ficam salvos no navegador de cada jogador.

## Publicar (Render)

Este repositório é um site estático de arquivo único (`index.html`, tudo embutido):

1. No [Render](https://dashboard.render.com): **New + → Static Site** e conecte este repositório.
2. **Build Command:** deixe vazio.
3. **Publish Directory:** `.`
4. **Create Static Site** — o Render gera o link público para compartilhar.

## Anúncios (opcional)

O jogo já tem a estrutura de anúncios do Google AdSense pronta, de forma discreta: banner leve no menu principal, na pausa e no fim de missão, e um intersticial só entre missões (no máximo 1 a cada 4 minutos, nunca nas 2 primeiras partidas, sempre com botão de fechar). Nada aparece sobre os controles de voo ou no meio da ação.

O ID do editor (`ca-pub-8197338159536499`) já está configurado no `index.html` (script oficial do Google para Auto ads + bloco `window.AIR_WARFARE_ADS`) e o `ads.txt` já está na raiz. Falta só o ID de cada bloco Display: crie os blocos no painel do AdSense (menu, pausa, fim de missão e intersticial) e preencha os `slots` no bloco `window.AIR_WARFARE_ADS` no topo do `index.html`. Enquanto os slots estiverem vazios, nenhum banner ocupa espaço na tela.
