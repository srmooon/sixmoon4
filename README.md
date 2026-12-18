# sixmoon 6

![sixmoon 6](shots/en/home.png)

**[English](#english)** · **[Português (Brasil)](#português-brasil)** · **[Español](#español)**

---

## English

**sixmoon 6** is **srmoon**'s compatibility layer that runs Xbox Series games on PC, from your own dump. It is the sixth generation of [sixmoon](https://github.com/srmooon/sixmoon): a fast engine underneath, the cloud, a ranking and a mods store on top, and a launcher made from scratch.

- **Download:** `sixmoon-setup.exe` from this repository's [Releases](https://github.com/srmooon/sixmoon6/releases/latest). It is only the installer: it fetches the newest sixmoon from the project's own releases at https://git.sixmoon.org/SrMoon/sixmoon/releases and installs it.
- **Code:** https://git.sixmoon.org/SrMoon/sixmoon
- **Site:** https://sixmoon.org (requirements, "Can my PC run it?" and the live ranking)
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): report bugs, ask for help, follow the news and talk to srmoon directly.

### What is new in 6.1

- **NVIDIA, AMD and Intel, each with its own build:** the installer and the update bring all three, and the launcher opens your card's by itself (its tag beside the 6: NVIDIA green, AMD red, Intel blue), with buttons to switch. Saves, settings and achievements are shared.
  - **NVIDIA:** DLSS, frame generation up to 6x, Reflex.
  - **AMD (a trial):** Radeon RX 6000 or newer, FSR 4 / FSR 3.1 with 2x frame generation, and Radeon fixes.
  - **Intel (a trial):** Intel Arc, XeSS, XeSS frame generation up to 4x, XeLL.
  - The AMD and Intel builds are not yet tested on such cards: if you have one, play and use **Send log**.
- **A tutorial in the launcher:** bubbles that show each part, with Next, Back and Skip.

### What is new in 6.0

- **Minigames while the shaders are prepared:** six games and a 71-question quiz in the preparation window; the game starts by itself at the end. A sixmoon idea: we know of no other port that has it.
- **Fewer memory crashes:** the game's memory is used bit by bit, so it no longer closes with a small or disabled page file. The launcher warns under 16 GB of RAM.
- **It is sixmoon 6 now:** the shortcut is renamed by itself; saves, settings and the install folder stay.

### From 5.0

- **Faster shaders:** new clean-up passes in the shader translator, brought in by **MrKitanoX**. On an RTX 5060 Ti (Series S profile, 1080p, DLSS Quality), from 31-33 to 37-39 fps.
- **Checked on every shader:** each of the game's 26,000 shaders is run before and after the passes by the shader oracle.
- **It is sixmoon 5 now:** the shortcut is renamed by itself; saves, settings and the install folder stay.

### From 4.0

- **More fps on a weaker processor:** with 6 cores, from 41 to 50 fps in our test.
- **Fewer big freezes:** shaders the driver lost are found and made again before you play.
- **Cheats rebuilt:** a teleport that lands on the ground, weapons, vehicles, character, clothes, body shape, world and camera.
- **Everyone's progress:** the ranking shows how far each player has got.
- **Saves** are written without stopping the game.

### From 3.0

- **A new look:** the moon behind every page, one thin dock of icons, your Discord account at its foot; the in-game F1 and F4 in the same style.
- **Saves in the cloud:** log in with Discord; every save goes up without holding the game and comes down on another PC. It can be turned off.
- **Ranked playthrough and ranking:** from zero to the end on sixmoon, no cheats or mods, checked by the server. Three lists: most achievements, fastest platinum and speedrun.
- **Mods store:** community mods, checked by the team, installed in one click (only the exact file that was checked).
- **Cheats on F4 only**, with three warnings before they go on.

### Numbers

Same save, RTX 5090 + Ryzen 9 9950X3D, NVIDIA only:

|  | sixmoon 1.3 | sixmoon 3 |
|---|---|---|
| 1440p, DLSS Quality, no frame generation | 34 fps | **~51–55 fps** |
| game RAM | 27 GB | **~10 GB** |

### How to install

1. Download `sixmoon-setup.exe` from [Releases](https://github.com/srmooon/sixmoon6/releases/latest) and open it.
2. It downloads the newest sixmoon and installs it, with a "sixmoon 6" shortcut in the Start menu (and on the desktop if you want). Coming from sixmoon 2, 3, 4 or 5? Its launcher updates itself; saves, shaders and settings stay.
3. Open sixmoon 6, pick your copy of the game on **Home** and press **PLAY**.

### The launcher, page by page

#### Home
Play, the ranked playthrough, and what needs you now: an update, the recommended settings, your copy of the game.

![Home](shots/en/home.png)

#### Ranking
How far each player has got, most achievements, fastest platinum and speedrun, with your place. The top 3 by time needs a checked video.

![Ranking](shots/en/ranking.png)

#### Your account
Log in with Discord, the cloud switch, your ranked playthrough (start one, play it, see if it still counts) and deleting your account.

![Your account](shots/en/account.png)

#### Mods
The store (search, install, send your own mod with its GitHub link) and the mods installed. With a mod on, achievements are off.

![Mods](shots/en/mods.png)

#### Trophies
What you earned and what is left, with a bar and a filter.

![Trophies](shots/en/achieve.png)

#### Settings
The modes as cards (Quality, Balanced, Performance, Max performance, Portwatch test, Custom) and each setting by section: Picture, Light, On screen, System, Controls. The same as the F1 menu.

![Settings](shots/en/settings.png)

#### Controls
Mouse and keyboard or pad, the keys, keyboard driving, mouse sensitivity and the DualSense options.

![Controls](shots/en/controls.png)

#### Saves
Back up the save, the folders, a backup before every start, and going back to any kept one.

![Saves](shots/en/saves.png)

#### Cheats
They come with sixmoon and are on F4 while playing. With cheats on, achievements are off.

![Cheats](shots/en/cheats.png)

#### More
Controls, Requirements, Tools, What's new, Discord and About.

![More](shots/en/more.png)

#### Tools
Logs and sending the log to srmoon, the update check, the language (Português, English, Español), installing and shortcuts.

![Tools](shots/en/tools.png)

#### Requirements
What your PC needs, what this PC has, and the downloads the game uses.

![Requirements](shots/en/require.png)

### Requirements

- An NVIDIA GeForce RTX graphics card with 10 GB of video memory or more (RTX 3080 10 GB, RTX 3060 12 GB and up). With less, the launcher warns you, but the game still starts. AMD Radeon RX 6000 or newer and Intel Arc cards run their own builds, still a trial.
- Windows 10/11, 64-bit.
- 16 GB of RAM at least, 32 GB recommended.
- Your own dump of the game (not included).

**Process name:** `sixmoon.exe`

---

## Português (Brasil)

O **sixmoon 6** é a camada de compatibilidade do **srmoon** que roda jogos de Xbox Series no PC, a partir do seu próprio dump. É a sexta geração do [sixmoon](https://github.com/srmooon/sixmoon): um motor rápido por baixo, a nuvem, um ranking e uma loja de mods por cima, e um launcher feito do zero.

- **Download:** o `sixmoon-setup.exe` nas [versões (Releases)](https://github.com/srmooon/sixmoon6/releases/latest) deste repositório. Ele é só o instalador: baixa o sixmoon mais novo das versões do próprio projeto em https://git.sixmoon.org/SrMoon/sixmoon/releases e instala.
- **Código:** https://git.sixmoon.org/SrMoon/sixmoon
- **Site:** https://sixmoon.org (requisitos, "Meu PC roda?" e o ranking ao vivo)
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): mande bugs, peça ajuda, acompanhe as novidades e fale direto com o srmoon.

### O que tem de novo na 6.1

- **NVIDIA, AMD e Intel, cada uma com a sua versão:** o instalador e a atualização trazem as três, e o launcher abre sozinho a da sua placa (a etiqueta ao lado do 6: NVIDIA verde, AMD vermelha, Intel azul), com botões para trocar. Saves, configurações e conquistas são os mesmos.
  - **NVIDIA:** DLSS, geração de quadros até 6x, Reflex.
  - **AMD (em teste):** Radeon RX 6000 ou mais nova, FSR 4 / FSR 3.1 com geração de quadros 2x, e consertos para Radeon.
  - **Intel (em teste):** Intel Arc, XeSS, geração de quadros do XeSS até 4x, XeLL.
  - As versões AMD e Intel ainda não foram testadas nessas placas: se você tem uma, jogue e use **Enviar log**.
- **Um tutorial no launcher:** balões que mostram cada parte, com Próximo, Voltar e Pular.

### O que tem de novo na 6.0

- **Minijogos enquanto os shaders são preparados:** seis jogos e um quiz de 71 perguntas na janela da preparação; o jogo abre sozinho no fim. Ideia do sixmoon: não conhecemos outro port que tenha isso.
- **Menos travas de memória:** a memória do jogo é usada aos poucos, e ele não fecha mais com o arquivo de paginação pequeno ou desligado. O launcher avisa com menos de 16 GB de RAM.
- **Agora é sixmoon 6:** o atalho troca de nome sozinho; saves, configurações e a pasta de instalação ficam.

### Da 5.0

- **Shaders mais rápidos:** novos passes de limpeza no tradutor de shaders, trazidos pelo **MrKitanoX**. Numa RTX 5060 Ti (perfil Series S, 1080p, DLSS Qualidade), de 31-33 para 37-39 fps.
- **Conferido em todos os shaders:** cada um dos 26 mil shaders do jogo é rodado antes e depois dos passes pelo oráculo de shaders.
- **Agora é sixmoon 5:** o atalho troca de nome sozinho; saves, configurações e a pasta de instalação ficam.

### Da 4.0

- **Mais fps com processador fraco:** com 6 núcleos, de 41 para 50 fps no nosso teste.
- **Menos travadas grandes:** shaders que o driver perdeu são vistos e refeitos antes de jogar.
- **Cheats refeitos:** teleporte que pousa no chão, armas, veículos, personagem, roupas, forma do corpo, mundo e câmera.
- **Progresso de todos:** o ranking mostra até onde cada jogador chegou.
- **Saves** são gravados sem parar o jogo.

### Da 3.0

- **Visual novo:** a lua atrás de cada página, uma barra fina de ícones e a sua conta do Discord embaixo; o F1 e o F4 dentro do jogo no mesmo estilo.
- **Saves na nuvem:** entre com o Discord; cada save sobe sem travar o jogo e desce em outro PC. Dá pra desligar.
- **Partida ranqueada e ranking:** do zero ao fim no sixmoon, sem cheats nem mods, conferida pelo servidor. Três listas: mais conquistas, platina mais rápido e speedrun.
- **Loja de mods:** mods da comunidade, conferidos pela equipe, instalados com um clique (só o arquivo exato que foi conferido).
- **Cheats só no F4**, com três avisos antes de ligar.

### Números

Mesmo save, RTX 5090 + Ryzen 9 9950X3D, só NVIDIA:

|  | sixmoon 1.3 | sixmoon 3 |
|---|---|---|
| 1440p, DLSS Qualidade, sem geração de quadros | 34 fps | **~51–55 fps** |
| RAM do jogo | 27 GB | **~10 GB** |

### Como instalar

1. Baixe o `sixmoon-setup.exe` nas [versões](https://github.com/srmooon/sixmoon6/releases/latest) e abra.
2. Ele baixa o sixmoon mais novo e instala, com o atalho "sixmoon 6" no menu Iniciar (e na área de trabalho, se você quiser). Vindo do sixmoon 2, 3, 4 ou 5? O launcher dele se atualiza sozinho; saves, shaders e configurações ficam.
3. Abra o sixmoon 6, escolha a sua cópia do jogo em **Início** e aperte **JOGAR**.

### O launcher, página por página

#### Início
Jogar, a partida ranqueada e o que precisa de você agora: uma atualização, a configuração recomendada, a sua cópia do jogo.

![Início](shots/pt/home.png)

#### Ranking
O progresso de todos, mais conquistas, platina mais rápido e speedrun, com a sua posição. O top 3 de tempo precisa de vídeo conferido.

![Ranking](shots/pt/ranking.png)

#### Sua conta
Entrar com o Discord, a chave da nuvem, a sua partida ranqueada (começar, jogar, ver se ainda vale) e apagar a conta.

![Sua conta](shots/pt/account.png)

#### Mods
A loja (procurar, instalar, mandar o seu mod com o link do GitHub) e os mods instalados. Com um mod ligado, as conquistas ficam desligadas.

![Mods](shots/pt/mods.png)

#### Conquistas
O que você ganhou e o que falta, com uma barra e um filtro.

![Conquistas](shots/pt/achieve.png)

#### Ajustes
Os modos em cartões (Qualidade, Equilibrado, Desempenho, Desempenho máximo, Teste do Portwatch, Personalizado) e cada configuração por seção: Imagem, Luz, Na tela, Sistema, Controles. O mesmo que o menu F1.

![Ajustes](shots/pt/settings.png)

#### Controles
Mouse e teclado ou controle, as teclas, dirigir no teclado, sensibilidade do mouse e as opções do DualSense.

![Controles](shots/pt/controls.png)

#### Saves
Copiar o save, as pastas, cópia antes de cada abertura e voltar pra qualquer cópia guardada.

![Saves](shots/pt/saves.png)

#### Cheats
Já vêm com o sixmoon e ficam no F4 durante o jogo. Com os cheats ativados, as conquistas ficam desligadas.

![Cheats](shots/pt/cheats.png)

#### Mais
Controles, Requisitos, Ferramentas, Novidades, Discord e Sobre.

![Mais](shots/pt/more.png)

#### Ferramentas
Logs e enviar o log pro srmoon, a procura de atualizações, o idioma (Português, English, Español), instalar e atalhos.

![Ferramentas](shots/pt/tools.png)

#### Requisitos
O que o seu PC precisa, o que este PC tem e os downloads que o jogo usa.

![Requisitos](shots/pt/require.png)

### Requisitos

- Uma placa de vídeo NVIDIA GeForce RTX com 10 GB de memória de vídeo ou mais (RTX 3080 10 GB, RTX 3060 12 GB pra cima). Com menos, o launcher avisa, mas o jogo abre. Placas AMD Radeon RX 6000 ou mais nova e Intel Arc rodam versões próprias, ainda em teste.
- Windows 10/11, 64 bits.
- 16 GB de RAM no mínimo, 32 GB recomendado.
- O seu próprio dump do jogo (não vem junto).

**Nome do processo:** `sixmoon.exe`

---

## Español

**sixmoon 6** es la capa de compatibilidad de **srmoon** que ejecuta juegos de Xbox Series en PC, desde tu propio dump. Es la sexta generación de [sixmoon](https://github.com/srmooon/sixmoon): un motor rápido por debajo, la nube, un ranking y una tienda de mods por encima, y un launcher hecho desde cero.

- **Descarga:** `sixmoon-setup.exe` en las [versiones (Releases)](https://github.com/srmooon/sixmoon6/releases/latest) de este repositorio. Es solo el instalador: descarga el sixmoon más nuevo de las versiones del propio proyecto en https://git.sixmoon.org/SrMoon/sixmoon/releases y lo instala.
- **Código:** https://git.sixmoon.org/SrMoon/sixmoon
- **Sitio:** https://sixmoon.org (requisitos, "¿Mi PC lo corre?" y el ranking en vivo)
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): reporta errores, pide ayuda, sigue las novedades y habla directo con srmoon.

### Qué hay de nuevo en 6.1

- **NVIDIA, AMD e Intel, cada una con su versión:** el instalador y la actualización traen las tres, y el launcher abre sola la de tu tarjeta (la etiqueta junto al 6: NVIDIA verde, AMD roja, Intel azul), con botones para cambiar. Partidas, ajustes y logros son los mismos.
  - **NVIDIA:** DLSS, generación de cuadros hasta 6x, Reflex.
  - **AMD (en prueba):** Radeon RX 6000 o más nueva, FSR 4 / FSR 3.1 con generación de cuadros 2x, y arreglos para Radeon.
  - **Intel (en prueba):** Intel Arc, XeSS, generación de cuadros de XeSS hasta 4x, XeLL.
  - Las versiones AMD e Intel aún no se probaron en esas tarjetas: si tienes una, juega y usa **Enviar log**.
- **Un tutorial en el launcher:** burbujas que muestran cada parte, con Siguiente, Volver y Saltar.

### Qué hay de nuevo en 6.0

- **Minijuegos mientras se preparan los shaders:** seis juegos y un quiz de 71 preguntas en la ventana de preparación; el juego se abre solo al final. Idea de sixmoon: no conocemos otro port que lo tenga.
- **Menos cierres por memoria:** la memoria del juego se usa poco a poco, y ya no se cierra con el archivo de paginación pequeño o desactivado. El launcher avisa con menos de 16 GB de RAM.
- **Ahora es sixmoon 6:** el acceso directo cambia de nombre solo; partidas, ajustes y la carpeta de instalación se quedan.

### De 5.0

- **Shaders más rápidos:** nuevos pases de limpieza en el traductor de shaders, traídos por **MrKitanoX**. En una RTX 5060 Ti (perfil Series S, 1080p, DLSS Calidad), de 31-33 a 37-39 fps.
- **Comprobado en todos los shaders:** cada uno de los 26 mil shaders del juego se ejecuta antes y después de los pases con el oráculo de shaders.
- **Ahora es sixmoon 5:** el acceso directo cambia de nombre solo; partidas, ajustes y la carpeta de instalación se quedan.

### De la 4.0

- **Más fps con un procesador débil:** con 6 núcleos, de 41 a 50 fps en nuestra prueba.
- **Menos tirones grandes:** los shaders que el driver perdió se encuentran y se rehacen antes de jugar.
- **Trucos rehechos:** teletransporte que aterriza en el suelo, armas, vehículos, personaje, ropa, forma del cuerpo, mundo y cámara.
- **Progreso de todos:** el ranking muestra hasta dónde llegó cada jugador.
- **Las partidas** se guardan sin parar el juego.

### De la 3.0

- **Aspecto nuevo:** la luna detrás de cada página, una barra fina de iconos y tu cuenta de Discord abajo; el F1 y el F4 del juego con el mismo estilo.
- **Partidas en la nube:** entra con Discord; cada partida sube sin trabar el juego y baja en otro PC. Se puede apagar.
- **Partida clasificatoria y ranking:** de cero al final en sixmoon, sin trucos ni mods, verificada por el servidor. Tres listas: más logros, platino más rápido y speedrun.
- **Tienda de mods:** mods de la comunidad, revisados por el equipo, instalados con un clic (solo el archivo exacto que se revisó).
- **Trucos solo en F4**, con tres avisos antes de activarlos.

### Números

Misma partida, RTX 5090 + Ryzen 9 9950X3D, solo NVIDIA:

|  | sixmoon 1.3 | sixmoon 3 |
|---|---|---|
| 1440p, DLSS Calidad, sin generación de fotogramas | 34 fps | **~51–55 fps** |
| RAM del juego | 27 GB | **~10 GB** |

### Cómo instalar

1. Descarga `sixmoon-setup.exe` de las [versiones](https://github.com/srmooon/sixmoon6/releases/latest) y ábrelo.
2. Descarga el sixmoon más nuevo y lo instala, con el acceso directo "sixmoon 6" en el menú Inicio (y en el escritorio si quieres). ¿Vienes de sixmoon 2, 3, 4 o 5? Su launcher se actualiza solo; partidas, shaders y ajustes se quedan.
3. Abre sixmoon 6, elige tu copia del juego en **Inicio** y pulsa **JUGAR**.

### El launcher, página por página

#### Inicio
Jugar, la partida clasificatoria y lo que te necesita ahora: una actualización, los ajustes recomendados, tu copia del juego.

![Inicio](shots/es/home.png)

#### Ranking
El progreso de todos, más logros, platino más rápido y speedrun, con tu puesto. El top 3 por tiempo necesita un video revisado.

![Ranking](shots/es/ranking.png)

#### Tu cuenta
Entrar con Discord, el interruptor de la nube, tu partida clasificatoria (empezarla, jugarla, ver si sigue contando) y borrar tu cuenta.

![Tu cuenta](shots/es/account.png)

#### Mods
La tienda (buscar, instalar, enviar tu mod con su enlace de GitHub) y los mods instalados. Con un mod activado, los logros quedan desactivados.

![Mods](shots/es/mods.png)

#### Logros
Lo que ganaste y lo que falta, con una barra y un filtro.

![Logros](shots/es/achieve.png)

#### Ajustes
Los modos en tarjetas (Calidad, Equilibrado, Rendimiento, Rendimiento máximo, Prueba de Portwatch, Personalizado) y cada ajuste por sección: Imagen, Luz, En pantalla, Sistema, Controles. Lo mismo que el menú F1.

![Ajustes](shots/es/settings.png)

#### Controles
Ratón y teclado o mando, las teclas, conducir con el teclado, sensibilidad del ratón y las opciones del DualSense.

![Controles](shots/es/controls.png)

#### Partidas
Copiar la partida, las carpetas, una copia antes de cada inicio y volver a cualquier copia guardada.

![Partidas](shots/es/saves.png)

#### Trucos
Vienen con sixmoon y están en F4 mientras juegas. Con los trucos activados, los logros quedan desactivados.

![Trucos](shots/es/cheats.png)

#### Más
Controles, Requisitos, Herramientas, Novedades, Discord y Acerca de.

![Más](shots/es/more.png)

#### Herramientas
Logs y enviar el log a srmoon, la búsqueda de actualizaciones, el idioma (Português, English, Español), instalar y accesos directos.

![Herramientas](shots/es/tools.png)

#### Requisitos
Lo que tu PC necesita, lo que tiene este PC y las descargas que usa el juego.

![Requisitos](shots/es/require.png)

### Requisitos

- Una tarjeta gráfica NVIDIA GeForce RTX con 10 GB de memoria de vídeo o más (RTX 3080 10 GB, RTX 3060 12 GB en adelante). Con menos, el launcher avisa, pero el juego abre. Las tarjetas AMD Radeon RX 6000 o más nuevas e Intel Arc usan versiones propias, aún en prueba.
- Windows 10/11, 64 bits.
- 16 GB de RAM como mínimo, 32 GB recomendado.
- Tu propio dump del juego (no incluido).

**Nombre del proceso:** `sixmoon.exe`
