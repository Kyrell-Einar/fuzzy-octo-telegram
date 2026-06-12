# Brainstorm de Design — Site de Aniversário com Parallax

<response>
<text>
<idea>
**Movimento de Design**: Celestial Romanticism (Romantismo Celestial) — inspirado em céus noturnos, observatórios antigos e cartas de amor astronômicas do século XIX.

**Princípios Centrais**:
1. Profundidade infinita — camadas de estrelas, nebulosas e partículas criam um cosmos navegável via scroll
2. Luz como emoção — brilhos dourados pontuam momentos importantes como constelações
3. Tipografia como poesia — texto serifado elegante que aparece flutuando entre as camadas
4. Tempo suspenso — animações lentas e etéreas, como se o universo desacelerasse para o amor

**Filosofia de Cores**: Azul-meia-noite profundo (#0a0e27) como base do cosmos, com dourado champanhe (#e8c87a) para estrelas e destaques, e rosa-nebulosa suave (#d9a5b3) para toques românticos. A escuridão não é tristeza — é o veludo onde as memórias brilham.

**Paradigma de Layout**: Vertical storytelling em camadas profundas — cada seção é uma "cena" do céu com elementos em diferentes velocidades de parallax (estrelas distantes lentas, lua média, texto rápido). Conteúdo posicionado assimetricamente, alternando esquerda/direita como uma dança.

**Elementos Assinatura**:
1. Campo de estrelas em parallax multi-camada que reage ao scroll e ao mouse
2. Constelação personalizada que se desenha conectando momentos do casal
3. Lua cheia que cresce/muda de posição conforme o scroll

**Filosofia de Interação**: O scroll é uma viagem pelo cosmos — cada movimento revela uma nova camada de memória. Mouse cria leve deslocamento das estrelas (parallax de profundidade).

**Animação**: Fade-in suaves de 600-800ms com ease-out ao entrar no viewport; estrelas cintilam com opacity loops de 3-5s; partículas flutuam lentamente; texto entra com translateY(30px) + opacity.

**Sistema Tipográfico**: "Cormorant Garamond" (display, itálico para frases românticas) + "Montserrat" (corpo, peso 300-400). Hierarquia: títulos enormes 4-6rem em serifa, corpo leve e arejado.
</idea>
</text>
<probability>0.08</probability>
</response>

<response>
<text>
<idea>
**Movimento de Design**: Scrapbook Editorial — inspirado em diários de viagem, polaroids coladas e revistas de moda vintage.

**Princípios Centrais**:
1. Memórias táteis — fotos com bordas de polaroid, fita adesiva e rotações sutis
2. Colagem orgânica — elementos sobrepostos em ângulos imperfeitos
3. Texturas de papel — fundos com grão e textura kraft

**Filosofia de Cores**: Creme papel-antigo (#f5efe2), terracota (#c96f4a), verde-sálvia (#8a9b6e). Cores quentes de tarde de outono que evocam nostalgia física.

**Paradigma de Layout**: Colagem assimétrica com elementos rotacionados; parallax aplicado a "recortes" que se movem em velocidades diferentes, como folhear um álbum.

**Elementos Assinatura**:
1. Polaroids com sombras realistas e fita washi
2. Anotações manuscritas com setas desenhadas
3. Selos e carimbos postais decorativos

**Filosofia de Interação**: Hover levanta as polaroids (rotação + escala); scroll move recortes em camadas.

**Animação**: Entradas com rotação sutil (-2deg a 2deg) + translateY; 400-600ms ease-out.

**Sistema Tipográfico**: "Caveat" (manuscrita para anotações) + "Playfair Display" (títulos) + "Lato" (corpo).
</idea>
</text>
<probability>0.07</probability>
</response>

<response>
<text>
<idea>
**Movimento de Design**: Jardim Impressionista — inspirado em Monet, jardins franceses e aquarelas botânicas.

**Princípios Centrais**:
1. Suavidade luminosa — gradientes aquarelados e desfoques suaves
2. Natureza viva — pétalas flutuantes e folhagens em parallax
3. Luz dourada de fim de tarde permeando tudo

**Filosofia de Cores**: Rosa-pêssego (#f7d4c9), lavanda (#c7b8e0), verde-água (#b8d8c8) sobre branco-marfim. Paleta de aquarela primaveril que evoca delicadeza e frescor.

**Paradigma de Layout**: Seções fluidas sem bordas definidas, separadas por ondas orgânicas; flores e pétalas em camadas parallax nas margens.

**Elementos Assinatura**:
1. Pétalas caindo em parallax contínuo
2. Molduras florais aquareladas
3. Divisores em forma de onda orgânica

**Filosofia de Interação**: Scroll suave com pétalas reagindo; hover faz flores "desabrocharem" levemente.

**Animação**: Movimentos flutuantes contínuos (float 6-8s ease-in-out infinite); entradas com blur(4px)→blur(0).

**Sistema Tipográfico**: "Parisienne" (script para destaques) + "Cormorant" (títulos) + "Nunito Sans" (corpo).
</idea>
</text>
<probability>0.06</probability>
</response>

---

## Escolha Final: Romantismo Celestial (Ideia 1)

O conceito de "viajar pelo cosmos das memórias" aproveita ao máximo o efeito parallax solicitado, com múltiplas camadas de estrelas em profundidade real. O contraste do azul-meia-noite com dourado cria um visual premium, emocionante e memorável — perfeito para um presente de aniversário inesquecível.
