## 🎨 Direção de Arte: Guia de Estilo Visual

### 1. Resolução e Regras Técnicas de Pixel Art

Para garantir que o jogo pareça um clássico moderno e rode perfeitamente em telas atuais sem borrar, adotaremos as seguintes restrições:

- **Resolução Base do Canvas:** **640 x 360 pixels** (proporção 16:9 nativa). Essa resolução permite uma escala perfeita (Pixel-Perfect) para 1080p (3x) e 4K (6x) sem distorcer os pixels.
- **Tamanho dos Grid/Tiles:** O cenário (tileset) será construído em blocos de **16x16 pixels** (fidelidade GBA).
- **Sprites dos Personagens:** O Sargento e os inimigos comuns usarão uma escala de **32x32 a 48x48 pixels**. Esse tamanho ligeiramente maior que o padrão de _Zelda_ é obrigatório para permitir expressividade nos rostos, olhos marcantes de anime e detalhes no uniforme policial.
- **Proibição Absoluta de Mixels:** É proibido misturar pixels de tamanhos diferentes na mesma tela. Se um elemento for rotacionado ou escalado por código, ele deve obedecer à resolução base de 640x360.

### 🌓 2. Traço e Sombreamento (O Casamento Anime 80s + HQ)

O estilo de renderização deve abandonar a suavidade dos jogos indies modernos e abraçar a crueza da Nona Arte.

- **Contornos (Outlines):** Personagens e objetos interativos devem ter contornos pretos puros (cor `#000000`) bem marcados. Cenários de fundo usam contornos em tons escuros da própria paleta para criar profundidade.
- **Sombras Duras (Cel-Shading):** O sombreamento dos personagens deve ter no máximo 2 níveis de transição (Cor Base $\rightarrow$ Sombra Escura), sem degradês suaves. Isso simula as células de animação pintadas à mão dos anos 80.
- **Hachuras e Dithering:** Para o tom Neo-Noir, usaremos a técnica de _dithering_ (padrões de pixels intercalados) e linhas finas pretas (_hachuras_) em áreas de sombra nos cenários, imitando o nanquim de quadrinhos independentes como _Sin City_ e as artes de Moebius.

### 🎨 3. Paletas de Cores (O Gótico Tropical)

Não usaremos uma paleta única para o jogo inteiro. Dividiremos a experiência em duas identidades cromáticas contrastantes que brigam na tela:

`[Paleta 1: Dia / Ordem] ──> Tons Lavados, Quentes, Sol de Rachar (Nostalgia VHS) [Paleta 2: Noite / Caos] ──> Tons Satúrados, Neon, Roxos e Vermelho Sangue (Noir)`

- **Paleta "Sol de Rachar" (Exploração e Fachada):** Usada nos momentos de calmaria ou início das missões. Inspirada nas cores vibrantes de _Minish Cap_, mas com um filtro levemente lavado de fita VHS. Tons dominantes: Verde-mangue, amarelo-ouro do sol nordestino, azul-piscina e o marrom da terra batida. Passa uma falsa sensação de segurança.
- **Paleta "Neon Sangrento" (Dungeons e Violência):** Ativada nas arenas Run and Gun, no Into-the-Screen e à noite. O sol desaparece e o Recife vira um pesadelo cibernético. Tons dominantes: Roxo-profundo e azul-marinho para os cenários sombrios; Magenta, cian e verde-limão em luzes de neon nas palafitas e prédios; e o **Vermelho Vivo** (exclusivo para o sangue e efeitos de dano), saltando aos olhos do jogador como um sinal de alerta.

### 🏙️ 4. Cenografia: Recife Neo-Noir Retrofuturista

A ambientação deve funder elementos históricos e geográficos reais com distopia tecnológica:

- **A Arquitetura:** Casarões coloniais coloridos e pontes de ferro antigas caindo aos pedaços, mas modificadas com fiação exposta, antenas parabólicas gigantescas e painéis de LED analógicos transmitindo ordens do governo federal.
- **A Natureza Opressora:** O manguezal não é apenas cenário, ele invade as estruturas. Raízes de pontes e árvores tropicais se entrelaçam com cabos de alta tensão. As fases de água no Rio Capibaribe devem mostrar um reflexo distorcido e oleoso das luzes da cidade na superfície da água escura de pixels.

### 📌 Diretriz Estética Especial para o seu Notion (Callout)

> **⚠️ A Regra do Sangue sobre o Pixel:** O sangue neste jogo nunca deve ser tratado como uma partícula genérica. Ele deve ter física própria. Quando o Sargento executa um inimigo ou toma dano, os pixels vermelhos devem "pintar" o tileset do cenário permanentemente até o fim da dungeon. Se o jogador passar correndo por uma poça de sangue, ele deve deixar pegadas vermelhas por alguns passos, lembrando-o visualmente do rastro de violência que está deixando para trás

**🎨 Paleta de Cores Inicial**

**🏛️ Bloco 1: "Sol de Rachar" (Exploração, Fachada e Recife Colonial)**  
_Tons quentes, tropicais, mas levemente lavados para simular a estética de fita VHS de anime antigo._

|**Código HEX**|Nome da Cor|Aplicação Principal no Jogo|
|---|---|---|
|#FFC857|Amarelo Casarão|Luz do sol do meio-dia, fachadas de Olinda/Recife Antigo.|
|#E85D04|Terracota Histórica|Telhas coloniais, tijolos expostos e terra batida.|
|#2B9348|Verde Mangue|Folhagem de coqueiros, vegetação do manguezal e águas rasas.|
|4EA8DE|Azul Capibaribe|Reflexo do céu limpo nos rios durante o dia.|
|DDBDF1|Linho Cru|A camisa do Sargento, roupas de civis (passa sensação de calor).|

**🌆 Bloco 2: "Neon Sangrento" (Dungeons, Noite e Violência)**  
_Cores frias e escuras para as sombras de quadrinhos, contrastando com neons berrantes e agressivos._

|**Código HEX**|Nome da Cor|Aplicação Principal no Jogo|
|---|---|---|
|#13111C|Sombra Opressora|O "Preto" do jogo. Usado para sombras duras de anime e becos.|
|#24243E|Azul Meia-Noite|Céu noturno, o asfalto molhado das dungeons urbanas.|
|#7209B7|Roxo Distópico|Sombras intermediárias, fumaça e iluminação de fundo.|
|#FF006E|Magenta Cyber-Brega|Luzes de neon nas palafitas, motéis e zonas da facção.|
|#00F5D4|Cian Perseguição|Giroflex da polícia, holofotes do helicóptero e do catamarã.|

**🩸 Bloco 3: As Cores de Alerta (O Absoluto)**  
_Essas cores quebram as regras e servem para direcionar o olho do jogador instantaneamente._

|**Código HEX**|Nome da Cor|Aplicação Principal no Jogo|
|---|---|---|
|#D90429|Vermelho Sangue|**Exclusivo:** Sangue das execuções, interface de vida crítica.|
|#FDF0D5|Branco Pérola|Brilho dos tiros (muzzle flash), dentes de inimigos rindo, luz da mira.|

**👁️ Como essa Paleta se comporta no Gameplay (Diretriz Visual)**  
**O Segredo do Contraste Psicológico:**  
Durante as fases de exploração no Recife Antigo, o cenário deve ser dominado pelo _Amarelo Casarão_ e _Verde Mangue_. O jogo parece esteticamente amigável, nostálgico.  
No segundo em que o tiroteio Run and Gun começa ou o Sargento saca a arma para executar alguém, a iluminação do cenário muda drasticamente (via código ou transição de painel): o ambiente é engolido pela _Sombra Opressora_ e pelo _Roxo Distópico_, fazendo com que o _Vermelho Sangue_ e o _Magenta Cyber-Brega_ saltem da tela de forma violenta. É o visual de _Zelda_ morrendo e dando lugar a _Akira_.