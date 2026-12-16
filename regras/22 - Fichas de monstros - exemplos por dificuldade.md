# Fichas de monstros: 30 exemplos por nível de ameaça

*Material de referência para ensinar uma IA a montar fichas de monstro para The Witcher TRPG. São 10 fichas por nível (Fácil, Médio, Difícil), no mesmo formato `statblock` já usado no vault (veja [[Para Todos, Uma Boa Noite]]).*

> [!info] Fontes e como ler
> - **Livro básico** (`regras-the-withcer.md`, bestiário p. 270–309): as perícias vêm como **bônus** (+X), somados ao atributo na hora da rolagem.
> - **A Witcher's Journal** e **Monsters on the Road** (em inglês): as perícias vêm como **base** (o atributo já está somado). Por isso aparecem marcadas com "(base)". Os nomes foram traduzidos para a terminologia do livro básico em português.
> - As habilidades estão resumidas com as minhas palavras. Para o texto completo e a lore, consulte a página indicada em cada ficha.
> - Quando o texto convertido do PDF não trazia algum dado, a ficha diz isso. Nada foi inventado.

---

## 1. Como a ameaça funciona (resumo das regras)

**Nível de ameaça: quão forte é o monstro.**

| Nível | Uso na mesa | Regra de encontro |
|---|---|---|
| **Fácil** | Um soldado treinado mata sozinho. Use em bandos | Número de monstros = jogadores + 2 |
| **Médio** | Sozinho ou com alguns fáceis | Cada médio substitui 3 fáceis |
| **Difícil** | Chefe. Batalha épica, normalmente sozinho | Grupo de até 5 enfrenta **um** difícil |

**Complexidade: quanto preparo o monstro exige.**

| Complexidade | Significado |
|---|---|
| **Simples** | Direto. Não pede plano nem preparo |
| **Complexo** | Fica mais fácil com preparo, mas dá para enfrentar sem |
| **Perigoso** | Só se enfrenta conhecendo o monstro. Sem isso, a luta é punitiva. Evite em emboscada |

## 2. Faixas de calibração (tiradas das 30 fichas abaixo)

| Campo | Fácil | Médio | Difícil |
|---|---|---|---|
| **Recompensa** | 10–30 | 100–1200 (típico: 500–800) | 1000–2000 |
| **PV** | 15–35 | 30–90 | 80–110 |
| **Armadura** | 0–8 | 0–20 | 0–20 |
| **CORPO** | 3–8 | 5–12 | 8–15 |
| **REF / DES** | 4–7 | 4–10 | 5–14 |
| **ATORD** | 3–7 | 5–9 | 8–11 |
| **Dano do ataque principal** | 1d6 a 3d6+2 | 3d6 a 6d6 | 5d6 a 8d6 |
| **Melhor perícia de combate** | +5 a +8 (base 12–13) | +6 a +9 (base 14–17) | +5 a +9 (base 14–24) |
| **Habilidades** | 0 a 2 simples (visão noturna, selvagem, líder) | 2 a 4 (regeneração, magia, ilusão, uma fraqueza clara) | 3 a 6 (voo, investida, regeneração forte, controle, resistências múltiplas) |

**Regras práticas para gerar uma ficha nova:**
1. Comece pelo nível e pela complexidade. Eles decidem a recompensa e as faixas da tabela acima.
2. Derivados (conferidos em todas as 30 fichas):
   - Calcule **M** = (CORPO + VON) ÷ 2, arredondado para baixo
   - **ATORD** = M, com teto 10. O demônio do livro básico é exceção e tem 11
   - **EST** = M × 5, sem teto
   - **PV** = EST nos monstros Fáceis e nos humanoides (como o mago); **PV = EST × 2** nos monstros Médios e Difíceis
   - **CORR** = VEL × 3
   - **SALTO** = CORR ÷ 5
   - **FARDO** = CORPO × 10
3. Todo monstro tem **pelo menos uma vulnerabilidade** (o óleo da categoria) e, se for Complexo ou Perigoso, uma fraqueza tática (bomba, sinal, luz, fogo).
4. "Perigoso" vem de uma habilidade que pune quem não conhece o monstro (fúria, teletransporte, invisibilidade, controle), não de mais PV.
5. Animais e humanoides **não** são vulneráveis à prata nem resistentes ao aço. Os demais monstros recebem metade do dano de aço.

---

## 3. Fácil

### Bandido
```statblock
name: Bandido
size: Médio
type: Humanoide
alignment: "Ameaça: Fácil / Simples — Recompensa 10"
ac: 5
hp: 20
speed: "CORR 12 · SALTO 2"
traits:
  - name: Atributos
    desc: "INT 3 · REF 6 · DES 5 · CORPO 5 · VEL 4 · EMP 3 · CRI 4 · VON 4 · SORTE 0 · ATORD 4 · EST 20 · FARDO 50 · REC 4 · VIGOR 0"
  - name: Perícias
    desc: "Esgrima +6, Besta +4, Lâminas Pequenas +5, Brigar +6, Esquivar/Escapar +4, Atletismo +4, Consciência +6, Furtividade +3, Sobrevivência no Ermo +5, Resistir a Magia +4, Resistir a Coerção +5, Tolerância +5, Coragem +7"
  - name: Vulnerabilidade
    desc: "Veneno do Enforcado."
  - name: Variações
    desc: "Camponês ou bandido fraco: REF e DES 3, PV 15. Veterano: REF e DES 7–8, PV 35."
  - name: Organização
    desc: "Bandos de 3 a 15, perto de cidades e estradas."
actions:
  - name: Espada longa de ferro
    desc: "Corpo a corpo. 2d6+2. CT 1."
  - name: Adaga
    desc: "Corpo a corpo. 1d6. CT 1."
  - name: Besta de mão
    desc: "Alcance 50 m. 2d6+2. Recarga lenta. CT 1."
loot: "Coroas (3d10), Itens comuns (1d6), Virotes (20), Capa de tecido duplo, Jaquetão de Aedirn, Calças acolchoadas"
```
*Fonte: livro básico, p. 270–272.*

### Arqueiro Scoia'tael
```statblock
name: Arqueiro Scoia'tael
size: Médio
type: Humanoide
alignment: "Ameaça: Fácil / Complexo — Recompensa 20"
ac: 5
hp: 25
speed: "CORR 21 · SALTO 4"
traits:
  - name: Atributos
    desc: "INT 4 · REF 6 · DES 7 · CORPO 5 · VEL 7 · EMP 3 · CRI 4 · VON 6 · SORTE 0 · ATORD 5 · EST 25 · FARDO 50 · REC 5 · VIGOR 0"
  - name: Perícias
    desc: "Arco e Flecha +8, Esgrima +6, Lâminas Pequenas +6, Brigar +4, Esquivar/Escapar +7, Atletismo +7, Consciência +9, Furtividade +8, Sobrevivência no Ermo +10, Resistir a Magia +4, Resistir a Coerção +6, Tolerância +7, Coragem +6"
  - name: Vulnerabilidade
    desc: "Veneno do Enforcado."
  - name: Especialista em emboscada
    desc: "Para se esconder, o comando todo usa o maior teste de Furtividade do grupo."
  - name: Munição rancorosa
    desc: "Atiram primeiro as flechas comuns. As flechas élficas ficam para alvos que desprezam ou que fogem."
  - name: Organização
    desc: "Comandos de 3 a 15, no ermo ou ao longo das estradas."
actions:
  - name: Arco longo
    desc: "Alcance 200 m. 4d6. CT 1."
  - name: Falcione de caçador
    desc: "Corpo a corpo. 3d6. CT 1."
  - name: Adaga
    desc: "Corpo a corpo. 1d6. CT 1."
  - name: Facas de arremesso
    desc: "Alcance 20 m. 1d6. CT 1."
loot: "Coroas (1d10), Itens comuns (1d6), Flechas (30), Flechas élficas (10), Capa de tecido duplo, Jaquetão de Aedirn, Calças acolchoadas"
```
*Fonte: livro básico, p. 274–275.*

### Afogador
```statblock
name: Afogador
size: Médio
type: Necrófago
alignment: "Ameaça: Fácil / Simples — Recompensa 10"
ac: 0
hp: 25
speed: "CORR 18 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 1 · REF 7 · DES 7 · CORPO 6 · VEL 6 · EMP 1 · CRI 1 · VON 4 · SORTE 0 · ATORD 5 · EST 25 · FARDO 60 · REC 5 · VIGOR 0"
  - name: Perícias
    desc: "Curta Distância +6, Brigar +6, Esquivar/Escapar +5, Atletismo +6, Consciência +8, Furtividade +5, Sobrevivência no Ermo +6, Resistir a Magia +4, Tolerância +6, Coragem +7 (o valor está ambíguo no texto convertido)"
  - name: Vulnerabilidades
    desc: "Óleo de Necrófago. Fogo: dano de fogo, inclusive o de estar em chamas, o afeta com vulnerabilidade."
  - name: Selvagem
    desc: "Usa INT 7 para Consciência e Sobrevivência no Ermo."
  - name: Imune a veneno
    desc: "Nenhum efeito de veneno o afeta."
  - name: Anfíbio
    desc: "Vive debaixo d'água sem se afogar e sem penalidade."
  - name: Mente impenetrável
    desc: "Imune a magia que afete pensamentos ou emoções."
  - name: Organização
    desc: "Grupos de 3 a 6, em rios, lagos e litoral."
actions:
  - name: Garras
    desc: "Corpo a corpo. 3d6. CT 1."
loot: "Cérebro de afogador, Língua de afogador, Essência da água (1d6/2)"
```
*Fonte: livro básico, p. 276–277.*

### Carniçal
```statblock
name: Carniçal
size: Médio
type: Necrófago
alignment: "Ameaça: Fácil / Perigoso — Recompensa 30"
ac: 0
hp: 25
speed: "CORR 18 · SALTO 4"
traits:
  - name: Atributos
    desc: "INT 1 · REF 6 · DES 7 · CORPO 6 · VEL 6 · EMP 1 · CRI 1 · VON 5 · SORTE 0 · ATORD 5 · EST 25 · FARDO 60 · REC 5 · VIGOR 0"
  - name: Perícias
    desc: "Curta Distância +6, Brigar +6, Esquivar/Escapar +6, Atletismo +7, Consciência +7, Furtividade +4, Sobrevivência no Ermo +6, Resistir a Magia +4, Tolerância +6, Coragem +7"
  - name: Vulnerabilidade
    desc: "Óleo de Necrófago."
  - name: Fúria (por que é Perigoso)
    desc: "Abaixo de 10 PV, entra em fúria: move e ataca toda rodada e regenera 3 PV por turno."
  - name: Saltar
    desc: "Salta sem precisar tomar impulso."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Selvagem
    desc: "Usa INT 6 para Consciência e Sobrevivência no Ermo."
  - name: Organização
    desc: "Grupos de 3 a 6, em campos de batalha e cemitérios."
actions:
  - name: Garras
    desc: "Corpo a corpo. 3d6. CT 1."
  - name: Mordida
    desc: "Corpo a corpo. 3d6+2. Sangramento (25%), PA -1. CT 1."
loot: "Medula de carniçal (1d6/2), Garras de carniçal (2), Extrato de veneno (1d6/2)"
```
*Fonte: livro básico, p. 278–279.*

### Aparição
```statblock
name: Aparição
size: Médio
type: Espectro
alignment: "Ameaça: Fácil / Perigoso — Recompensa 30"
ac: 0
hp: 25
speed: "CORR 15 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 4 · REF 6 · DES 5 · CORPO 5 · VEL 5 · EMP 1 · CRI 1 · VON 6 · SORTE 0 · ATORD 5 · EST 25 · FARDO 50 · REC 5 · VIGOR 0"
  - name: Perícias
    desc: "Esgrima +7, Curta Distância +6, Brigar +6, Esquivar/Escapar +6, Atletismo +5, Consciência +8, Furtividade +9, Sobrevivência no Ermo +6, Resistir a Magia +6, Tolerância +7"
  - name: Vulnerabilidades
    desc: "Óleo de Espectro. Dentro de uma bomba de Pó de Lua ou de um círculo de Yrden, não pode ficar incorpórea nem se teletransportar."
  - name: Movida pela raiva
    desc: "Não pode ser convencida nem intimidada."
  - name: Transição (por que é Perigosa)
    desc: "Como defesa, usa Lançar Feitiço para ficar incorpórea. Se passar, anula o ataque e nada físico a atinge até o próximo turno."
  - name: Teletransporte
    desc: "Com a ação de movimento, aparece até 10 m adiante, normalmente atrás do alvo, e ataca."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Organização
    desc: "Grupos de 3 a 21, em campos de batalha e cemitérios."
actions:
  - name: Espada de aparição
    desc: "Corpo a corpo. 3d6. CT 1."
  - name: Lanterna de aparição
    desc: "Corpo a corpo. 2d6+2. Fogo (25%). CT 1."
loot: "Essência de aparição (1d6/2), Pó espectral (1d6/2), Pó infundido (1d6/2). As armas somem com ela."
```
*Fonte: livro básico, p. 282–283.*

### Lobo
```statblock
name: Lobo
size: Médio
type: Fera
alignment: "Ameaça: Fácil / Simples — Recompensa 10"
ac: 0
hp: 20
speed: "CORR 21 · SALTO 4"
traits:
  - name: Atributos
    desc: "INT 1 · REF 4 · DES 6 · CORPO 5 · VEL 7 · EMP 1 · CRI 1 · VON 4 · SORTE 0 · ATORD 4 · EST 20 · FARDO 50 · REC 4 · VIGOR 0"
  - name: Perícias
    desc: "Curta Distância +6, Brigar +6, Esquivar/Escapar +6, Atletismo +6, Consciência +6, Furtividade +6, Sobrevivência no Ermo +9, Resistir a Magia +2, Tolerância +5, Coragem +6"
  - name: Vulnerabilidade
    desc: "Óleo de Fera. É animal: não tem fraqueza à prata nem resistência ao aço."
  - name: Rastrear pelo cheiro
    desc: "Rastreia sem pistas visuais ou sonoras, sem penalidade."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Líder (warg)
    desc: "Com um warg vivo, a matilha ganha +4 de Coragem e segue ordens simples. Warg: INT 2, REF 5, DES 7, CORPO 6, VEL 8, VON 6, ATORD 6, CORR 24, PV 30."
  - name: Organização
    desc: "Grupos de 3 a 6, em florestas e planícies."
actions:
  - name: Mordida
    desc: "Corpo a corpo. 2d6. CT 1."
loot: "Sebo (1d6), Pele de lobo, Fígado de lobo, Ossos de fera (1d6)"
```
*Fonte: livro básico, p. 286–287.*

### Sereia
```statblock
name: Sereia
size: Grande
type: Híbrido
alignment: "Ameaça: Fácil / Complexo — Recompensa 20"
ac: 0
hp: 35
speed: "CORR 24 · SALTO 4 (voa)"
traits:
  - name: Atributos
    desc: "INT 3 · REF 7 · DES 7 · CORPO 6 · VEL 8 · EMP 3 · CRI 3 · VON 8 · SORTE 0 · ATORD 7 · EST 35 · FARDO 60 · REC 7 · VIGOR 0"
  - name: Perícias
    desc: "Curta Distância +7, Brigar +7, Esquivar/Escapar +6, Atletismo +8, Consciência +7, Furtividade +8, Sobrevivência no Ermo +7, Resistir a Magia +6, Resistir a Coerção +6, Tolerância +6, Coragem +5"
  - name: Vulnerabilidades
    desc: "Óleo de Híbrido. Em terra, REF, DES e VEL caem para 2."
  - name: Ilusão
    desc: "Parece uma mulher bonita. Um teste de Lançar Feitiço ND 15 desfaz a ilusão."
  - name: Grito sônico
    desc: "Gasta o turno: todos a até 10 m fazem teste de Atordoamento com -1."
  - name: Anfíbio
    desc: "Vive debaixo d'água sem penalidade."
  - name: Voar
    desc: "Voa como movimento. Cai se for atordoada ou levar mais de 5 de dano num golpe; então faz Atletismo ND 16 ou leva dano de queda igual aos metros caídos."
  - name: Organização
    desc: "Grupos de 3 a 6, no mar e no litoral."
actions:
  - name: Garras
    desc: "Corpo a corpo. 2d6+2. PA +1. CT 1."
  - name: Cauda
    desc: "Corpo a corpo. 3d6+2. CT 1."
loot: "Cordas vocais de sereia, Essência da água (1d6), Itens comuns (1d6/3)"
```
*Fonte: livro básico, p. 290–291.*

### Endriúga
```statblock
name: Endriúga (trabalhadora)
size: Grande
type: Insectoide
alignment: "Ameaça: Fácil / Perigoso — Recompensa 30"
ac: 8
hp: 35
speed: "CORR 21 · SALTO 4"
traits:
  - name: Atributos
    desc: "INT 1 · REF 6 · DES 7 · CORPO 8 · VEL 7 · EMP 1 · CRI 1 · VON 6 · SORTE 0 · ATORD 7 · EST 35 · FARDO 80 · REC 7 · VIGOR 0"
  - name: Perícias
    desc: "Não aparecem no texto convertido do PDF. Conferir no livro, p. 294–295."
  - name: Vulnerabilidade
    desc: "Óleo de Insectoide."
  - name: Resistências
    desc: "Metade do dano de sangramento e cortante."
  - name: Imune a veneno
    desc: "Não recebe dano de veneno."
  - name: Saltar
    desc: "Salta até 4 m sem impulso. Buraco ou muro não protege."
  - name: Selvagem
    desc: "Usa INT 6 para Consciência e Sobrevivência no Ermo."
  - name: Subespécies
    desc: "Trabalhadora: garras com Veneno (25%). Guerreira: cauda de 4d6+2 com Veneno (50%). Macho: dispara espinhos num raio de 5 m (esquivar ou bloquear ND 15; cada ponto abaixo = 1d6 e envenenamento). Rainha: use a ficha da aracna."
  - name: Organização
    desc: "Grupos de 3 a 9, em pântanos e planícies alagadas."
actions:
  - name: Garras
    desc: "Corpo a corpo. 3d6. CT 1."
loot: "Extrato de veneno (1d6/2), Saliva de endriúga (1d6/2), Escama de quitina (1d6/2)"
```
*Fonte: livro básico, p. 294–295.*

### Nekker
```statblock
name: Nekker
size: Pequeno
type: Ogroide
alignment: "Ameaça: Fácil / Complexo — Recompensa 10"
ac: 0
hp: 15
speed: "CORR 18 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 2 · REF 5 · DES 7 · CORPO 3 · VEL 6 · EMP 2 · CRI 2 · VON 4 · SORTE 0 · ATORD 3 · EST 15 · FARDO 30 · REC 3 · VIGOR 0"
  - name: Perícias
    desc: "Brigar +5, Curta Distância +5, Esquivar/Escapar +6, Atletismo +7, Consciência +8, Furtividade +8, Sobrevivência no Ermo +8, Resistir a Magia +4, Resistir a Coerção +9, Tolerância +6, Coragem +6"
  - name: Vulnerabilidade
    desc: "Óleo de Ogroide."
  - name: Líder (por que é Complexo)
    desc: "Com o chefe nekker vivo, o bando ganha +4 de Coragem e segue ordens complexas. Chefe: INT 2, REF 6, DES 8, CORPO 4, VEL 7, VON 5, ATORD 4, CORR 21, PV 20."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Organização
    desc: "Bandos de 3 a 12, em planícies e florestas."
actions:
  - name: Garras
    desc: "Corpo a corpo. 2d6. CT 1."
loot: "Dente de nekker (1d6/2), Garras de nekker (2), Coração de nekker (1)"
```
*Fonte: livro básico, p. 302–303.*

### Harpia
```statblock
name: Harpia
size: Médio
type: Híbrido
alignment: "Ameaça: Fácil / Simples — Recompensa 15"
ac: 0
hp: 20
speed: "CORR 9 · SALTO 1 (voa)"
traits:
  - name: Atributos
    desc: "INT 1 · REF 4 · DES 5 · CORPO 5 · VEL 3 · EMP 2 · CRI 2 · VON 4 · ATORD 4 · EST 20 · FARDO 50 · REC 4"
  - name: Perícias (base)
    desc: "Atletismo 7, Consciência 14, Brigar 13, Coragem 9, Tolerância 7, Intimidação 8, Físico 10, Resistir a Magia 8, Furtividade 11, Sobrevivência no Ermo 13 · Esquivar 6, Reposicionar 7, Bloquear 12"
  - name: Vulnerabilidade
    desc: "Óleo de Híbrido."
  - name: Inteligência
    desc: "Selvagem: ataca o mais próximo ou quem a atacou por último."
  - name: Táticas
    desc: "Covarde sozinha. Ataca em bando, mergulha, golpeia e volta ao ar. No chão, morre rápido; lutar em espaço fechado tira a vantagem dela."
  - name: Organização
    desc: "Bandos de 4 a 8, em montanhas e litoral."
actions:
  - name: Garras
    desc: "ATQ 12. Cortante. 2d6+4. CT 1."
  - name: Bater de asas
    desc: "ATQ 12. Concussão. 1d6+2. Desequilíbrio (30%). CT 1."
loot: "Penas de harpia (1d6), Garras de harpia (1d6/3), Itens comuns do ninho (1d6), Ovos de harpia do ninho (1d6/2)"
```
*Fonte: A Witcher's Journal, p. 56–57.*

---

## 4. Médio

### Mago
```statblock
name: Mago
size: Médio
type: Humanoide
alignment: "Ameaça: Médio / Simples — Recompensa 100"
ac: 0
hp: 30
speed: "CORR 15 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 7 · REF 7 · DES 6 · CORPO 5 · VEL 5 · EMP 4 · CRI 5 · VON 8 · SORTE 0 · ATORD 7 · EST 30 · FARDO 50 · REC 7 · VIGOR 10"
  - name: Perícias
    desc: "Cajado/Lança +6, Lançar Feitiço +7, Criar Hex +6, Criar Ritual +5, Esquivar/Escapar +8, Atletismo +5, Consciência +7, Furtividade +5, Sobrevivência no Ermo +5, Resistir a Magia +7, Resistir a Coerção +7, Tolerância +5, Coragem +6"
  - name: Vulnerabilidades
    desc: "Veneno do Enforcado. Dimerítio: ao tocá-lo, o Vigor cai a 0 e aplica-se a tabela de efeitos (p. 167)."
  - name: Magia
    desc: "Feitiços: Aenye, Glamour, Pó para Cegar, Rhewi, Teletransporte. Rituais: Jarro de Feitiço, Ritual da Magia. Hexes: O Comichão Eterno, A Hex das Sombras. Pode trocar por outros da seção de Magia (p. 99)."
  - name: Táticas
    desc: "Perigoso à distância. Sem o cajado, gasta mais energia e se esgota rápido. Quase nunca usa armadura."
  - name: Organização
    desc: "Normalmente sozinho, em cidades ou torres isoladas."
actions:
  - name: Cajado de ferro
    desc: "Corpo a corpo. 3d6. Foco (2). CT 2."
  - name: Adaga
    desc: "Corpo a corpo. 1d6. CT 1."
loot: "Coroas (5d10), Itens comuns (1d6), Itens estranhos (1d6/2), Quintessência (1d6/2), Kit de alquimia, Sopro de súcubo"
```
*Fonte: livro básico, p. 272–273.*

### Bruxa sepulcral
```statblock
name: Bruxa Sepulcral
size: Médio
type: Necrófago
alignment: "Ameaça: Médio / Complexo — Recompensa 500"
ac: 0
hp: 60
speed: "CORR 21 · SALTO 4"
traits:
  - name: Atributos
    desc: "INT 6 · REF 10 · DES 10 · CORPO 7 · VEL 7 · EMP 3 · CRI 3 · VON 6 · SORTE 0 · ATORD 6 · EST 30 · FARDO 70 · REC 6 · VIGOR 0"
  - name: Perícias
    desc: "Curta Distância +8, Brigar +6, Esquivar/Escapar +8, Atletismo +6, Consciência +8, Furtividade +8, Sobrevivência no Ermo +6, Resistir a Magia +10, Resistir a Coerção +10, Tolerância +7, Coragem +9"
  - name: Vulnerabilidades
    desc: "Óleo de Necrófago. Língua: se alguém aparar o ataque de língua com arma branca, a língua é cortada; ela leva 5 de dano e não a usa mais."
  - name: Círculo da caveira
    desc: "Leva 1 hora para fazer. A até 100 m dele, ganha +3 em todas as ações."
  - name: Comandar necrófagos
    desc: "No lugar de atacar, dá uma ordem simples a cada necrófago a até 20 m."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Organização
    desc: "Sozinha, em cemitérios e cavernas."
actions:
  - name: Garras
    desc: "Corpo a corpo. 5d6. Sangramento (50%). CT 2."
  - name: Mordida
    desc: "Corpo a corpo. 6d6. Veneno (75%). CT 1."
  - name: Língua
    desc: "Alcance 4 m. 3d6+2. Veneno (100%). CT 1."
loot: "Orelha de bruxa sepulcral (2), Dentes de bruxa (1d6/2), Extrato de veneno (1d6), Runa aleatória, Pertences estranhos (1d6)"
```
*Fonte: livro básico, p. 280–281.*

### Aparição diurna
```statblock
name: Aparição Diurna
size: Médio
type: Espectro
alignment: "Ameaça: Médio / Perigoso — Recompensa 800"
ac: 0
hp: 60
speed: "CORR 18 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 5 · REF 8 · DES 6 · CORPO 7 · VEL 6 · EMP 1 · CRI 1 · VON 9 · SORTE 0 · ATORD 6 · EST 30 · FARDO 70 (pela regra CORPO × 10; o texto convertido diz 6) · REC 6 · VIGOR 0"
  - name: Perícias
    desc: "Lançar Feitiço +6, Curta Distância +8, Brigar +7, Esquivar/Escapar +9, Atletismo +4, Consciência +10, Furtividade +10, Sobrevivência no Ermo +5, Resistir a Magia +7, Tolerância +7"
  - name: Vulnerabilidades
    desc: "Óleo de Espectro. Pó de Lua ou Yrden impedem incorporeidade e teletransporte. Sob o luar: -2 em todas as ações."
  - name: Movida pela raiva
    desc: "Não pode ser convencida nem intimidada."
  - name: Incorpórea
    desc: "Sempre incorpórea: imune a ataque físico, sangramento e veneno."
  - name: Dança do meio-dia (por que é Perigosa)
    desc: "Cria 3 cópias a pelo menos 5 m do alvo. As cópias não atacam e usam a defesa dela. Cada cópia drena 3 PV por rodada do alvo mais próximo e cura a aparição. Um golpe destrói uma cópia."
  - name: Pó demoníaco
    desc: "Lançar Feitiço contra um alvo a até 5 m. Se acertar, cega por 1d6 rodadas."
  - name: Organização
    desc: "Sozinha, perto de comunidades rurais."
actions:
  - name: Garras
    desc: "Corpo a corpo. 5d6. Ablação. CT 2."
loot: "Essência de aparição (1d6), Pó de espectro (1d6), Pó infundido (1d6), Essência leve (1d6/2)"
```
*Fonte: livro básico, p. 284–285.*

### Lobisomem
```statblock
name: Lobisomem
size: Grande
type: Amaldiçoado
alignment: "Ameaça: Médio / Complexo — Recompensa 500"
ac: 8
hp: 60
speed: "CORR 27 · SALTO 5"
traits:
  - name: Atributos
    desc: "INT 6 · REF 8 · DES 8 · CORPO 7 · VEL 9 · EMP 1 · CRI 3 · VON 5 · SORTE 0 · ATORD 6 · EST 30 · FARDO 70 · REC 6 · VIGOR 0"
  - name: Perícias
    desc: "Curta Distância +9, Brigar +8, Esquivar/Escapar +8, Atletismo +8, Consciência +10, Furtividade +9, Sobrevivência no Ermo +9, Resistir a Magia +9, Resistir a Coerção +10, Tolerância +8, Coragem +10"
  - name: Vulnerabilidades
    desc: "Óleo Amaldiçoado. Bomba de Pó de Lua: não regenera enquanto durar o efeito."
  - name: Regeneração
    desc: "Regenera 5 PV por rodada."
  - name: Rastrear pelo cheiro
    desc: "Rastreia sem pistas visuais ou sonoras."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Licantropia
    desc: "O amaldiçoado tem 30% de chance de se transformar a cada noite, quando a lua sobe. Forma de besta: REF +2, CORPO +3, VEL +4, EMP -5."
  - name: Organização
    desc: "Sozinho, em florestas ou perto de povoados."
actions:
  - name: Garras
    desc: "Corpo a corpo. 4d6+2. Sangramento (25%). CT 2."
  - name: Mordida
    desc: "Corpo a corpo. 5d6. Sangramento (75%). CT 1."
loot: "Pele de lobisomem, Saliva de lobisomem (1d6), Itens aleatórios (1d6)"
```
*Fonte: livro básico, p. 288–289.*

### Troll de pedra
```statblock
name: Troll de Pedra
size: Grande
type: Ogroide
alignment: "Ameaça: Médio / Perigoso — Recompensa 800"
ac: 20
hp: 80
speed: "CORR 12 · SALTO 2"
traits:
  - name: Atributos
    desc: "INT 3 · REF 8 · DES 7 · CORPO 12 · VEL 4 · EMP 6 · CRI 7 · VON 4 · SORTE 0 · ATORD 8 · EST 40 · FARDO 120 · REC 8 · VIGOR 0"
  - name: Perícias
    desc: "Brigar +8, Esquivar/Escapar +5, Atletismo +3, Consciência +9, Furtividade +3, Sobrevivência no Ermo +7, Resistir a Magia +8, Resistir a Coerção +6, Tolerância +8, Coragem +10"
  - name: Vulnerabilidades
    desc: "Óleo de Ogroide. Ponto fraco: o estômago tem só 5 de armadura e nenhuma resistência."
  - name: Força de esmagamento
    desc: "Golpes que não podem ser aparados e causam dano de ablação dobrado."
  - name: Resistências
    desc: "Metade do dano perfurante, de concussão e cortante."
  - name: Conversa
    desc: "Fala com dificuldade e pode ser convencido. Muitas vilas contratam trolls para cuidar de pontes, pagos em vodca."
  - name: Organização
    desc: "Sozinho ou em pequenos grupos."
actions:
  - name: Soco
    desc: "Corpo a corpo. 6d6. CT 1."
  - name: Pedregulhos lançados
    desc: "Quando está a mais de 6 m do alvo. Alcance 16 m. 5d6."
loot: "Pele de troll (1d6), Fígado de troll (1), Rocha (2d10), Itens comuns (1d6)"
```
*Fonte: livro básico, p. 304–305. O Mogo, em [[Para Todos, Uma Boa Noite]], usa esta ficha.*

### Felinantropo (werecat)
```statblock
name: Felinantropo
size: Grande
type: Amaldiçoado
alignment: "Ameaça: Médio / Complexo — Recompensa 500"
ac: 6
hp: 50
speed: "CORR 30 · SALTO 6"
traits:
  - name: Atributos
    desc: "INT 6 · REF 9 · DES 8 · CORPO 5 · VEL 10 · EMP 1 · CRI 3 · VON 6 · ATORD 5 · EST 25 · FARDO 50 · REC 5"
  - name: Perícias (base)
    desc: "Atletismo 17, Consciência 16, Brigar 17, Coragem 15, Tolerância 14, Intimidação 16, Físico 14, Resistir a Coerção 16, Resistir a Magia 16, Furtividade 18, Sobrevivência no Ermo 14, Língua (Comum ou Língua Antiga) 14 · Esquivar 16, Reposicionar 18, Bloquear 17"
  - name: Vulnerabilidades
    desc: "Óleo Amaldiçoado. Bomba de Pó de Lua: não regenera enquanto durar o efeito."
  - name: Regeneração
    desc: "3 PV por turno. Se foge e se esconde, volta inteiro em minutos para caçar de novo."
  - name: Aliados felinos
    desc: "Conversa com outros felinos e os usa para cercar a presa."
  - name: Escalador e bote
    desc: "Escala 12 m por rodada. Com a ação de movimento, salta 6 m parado, na horizontal ou na vertical."
  - name: Sentir magia
    desc: "Percebe magia, maldição ou feitiço sendo lançado a até 20 m."
  - name: Visão noturna superior
    desc: "Não sofre penalidade nem no escuro total."
  - name: Ailurantropia
    desc: "30% de chance de transformação a cada noite de lua. Forma de besta: CORPO +1, REF e DES +2, VEL +5, EMP -5."
actions:
  - name: Mordida
    desc: "ATQ 17. Perfurante. 5d6. Equilibrada, Sangramento (25%). CT 1."
  - name: Garras
    desc: "ATQ 17. Cortante. 4d6. Equilibrada. CT 2."
loot: "Quinta essência (1d6/2), Itens comuns (1d6), Dentes de felinantropo (1d6/2)"
```
*Fonte: Monsters on the Road, p. 7–8.*

### Glustyworp
```statblock
name: Glustyworp
size: Grande
type: Insectoide
alignment: "Ameaça: Médio / Perigoso — Recompensa 500"
ac: 10
hp: 70
speed: "CORR 21 · SALTO 4"
traits:
  - name: Atributos
    desc: "INT 1 · REF 8 · DES 7 · CORPO 10 · VEL 7 · EMP 1 · CRI 3 · VON 5 · ATORD 7 · EST 35 · FARDO 100 · REC 7"
  - name: Perícias (base)
    desc: "Atletismo 15, Consciência 14, Brigar 17, Coragem 14, Tolerância 17, Intimidação 13, Físico 20, Resistir a Magia 12, Furtividade 16, Sobrevivência no Ermo 15 · Esquivar 16, Reposicionar 12, Bloquear 17"
  - name: Vulnerabilidades
    desc: "Óleo de Insectoide. Em terra, REF, DES e VEL caem para 3."
  - name: Resistência
    desc: "Metade do dano cortante. Lança ou maça funcionam melhor."
  - name: Antenas sensíveis
    desc: "Percebe qualquer movimento na água a até 10 m, mas não sabe o que é."
  - name: Camuflagem (por que é Perigoso)
    desc: "+5 em Furtividade parado no seu terreno. Parece um tronco boiando e puxa a presa para a água."
  - name: Anfíbio
    desc: "Vive debaixo d'água sem penalidade."
actions:
  - name: Mordida
    desc: "ATQ 17. Perfurante. 6d6. Ablação, Sangramento (75%). CT 1."
  - name: Garras
    desc: "ATQ 17. Cortante. 4d6. Longo alcance, Agarrar. CT 2."
  - name: Golpe de cauda
    desc: "ATQ 15. Concussão. 5d6. Atordoar (0). CT 1."
loot: "Quitina (1d6), Estômago de glustyworp (1), Mofo verde (1d6)"
```
*Fonte: Monsters on the Road, p. 5–6.*

### Foglet
```statblock
name: Foglet
size: Médio
type: Necrófago
alignment: "Ameaça: Médio / Perigoso — Recompensa 800"
ac: 0
hp: 60
speed: "CORR 18 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 5 · REF 8 · DES 8 · CORPO 7 · VEL 6 · EMP 3 · CRI 3 · VON 6 · ATORD 6 · EST 30 · FARDO 70 · REC 6"
  - name: Perícias (base)
    desc: "Atletismo 16, Consciência 14, Brigar 12, Coragem 12, Tolerância 10, Intimidação 13, Físico 9, Resistir a Magia 14, Furtividade 15, Sobrevivência no Ermo 12 · Esquivar 15, Reposicionar 16, Bloquear 15"
  - name: Vulnerabilidades
    desc: "Óleo de Necrófago, bomba de Pó de Lua, bomba de Dimerítio (impede a névoa), Yrden."
  - name: Névoa e invisibilidade (por que é Perigoso)
    desc: "Dentro da névoa, fica invisível: +10 em Furtividade e +5 no ataque. Mesmo quem o ouve tem -3 para atacar e defender. Fica visível ao atacar, ao sair da névoa ou dentro de Yrden ou Pó de Lua."
  - name: Cópias ilusórias
    desc: "Na névoa, com uma ação, cria 4 cópias que se movem e agem. Um golpe desfaz uma cópia."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Organização
    desc: "Sozinho, em cavernas e pântanos."
actions:
  - name: Garras
    desc: "ATQ 15. Cortante. 3d6+2. CT 2."
loot: "Dentes de foglet (1d6/2), Pó infundido (1d6), Fósforo (2d6), Essência de foglet (1d6)"
```
*Fonte: A Witcher's Journal, p. 18–19.*

### Bullvore
```statblock
name: Bullvore
size: Grande
type: Necrófago
alignment: "Ameaça: Médio / Complexo — Recompensa 500"
ac: 8
hp: 90
speed: "CORR 9 · SALTO 1"
traits:
  - name: Atributos
    desc: "INT 2 · REF 5 · DES 4 · CORPO 12 · VEL 3 · EMP 1 · CRI 2 · VON 6 · ATORD 9 · EST 45 · FARDO 120 · REC 9"
  - name: Perícias (base)
    desc: "Atletismo 10, Consciência 10, Brigar 14, Coragem 15, Tolerância 20, Intimidação 14, Físico 20, Resistir a Coerção 14, Resistir a Magia 14, Furtividade 5, Sobrevivência no Ermo 7 · Esquivar 13, Reposicionar 10, Bloquear 14"
  - name: Vulnerabilidades
    desc: "Óleo de Necrófago. Bomba de Pó de Lua."
  - name: Regeneração
    desc: "4 PV por turno, como um troll."
  - name: Imunidades
    desc: "Veneno e sangramento."
  - name: Vômito cáustico
    desc: "Com uma ação, cospe ácido num alvo a até 8 m (base 13). Bloquear com escudo destrói o escudo."
  - name: Investida
    desc: "Carrega sem se importar com aliados no caminho. Se bater numa parede, abre uma brecha para um golpe fatal."
  - name: Chefe de bando
    desc: "Costuma mandar em rotfiends e nekkers, e pode explodir os rotfiends com o vômito."
  - name: Organização
    desc: "Sozinho (ou à frente de necrófagos menores), em cavernas."
actions:
  - name: Garras
    desc: "ATQ 14. Cortante. 3d6+3. CT 2."
  - name: Chifrada
    desc: "ATQ 14. Perfurante. 5d6. Sangramento (50%). CT 1."
loot: "Cérebro de bullvore (1), Sangue de bullvore (2d6), Olhos de bullvore (1d6/3), Linho (1d6), Barbante (2d6)"
```
*Fonte: A Witcher's Journal, p. 16–17.*

### Fênix
```statblock
name: Fênix
size: Enorme
type: Draconídeo
alignment: "Ameaça: Médio / Perigoso — Recompensa 1200"
ac: 10
hp: 90
speed: "CORR 30 · SALTO 6 (voa)"
traits:
  - name: Atributos
    desc: "INT 5 · REF 9 · DES 10 · CORPO 10 · VEL 10 · EMP 5 · CRI 3 · VON 8 · ATORD 9 · EST 45 · FARDO 100 · REC 9"
  - name: Perícias (base)
    desc: "Atletismo 16, Consciência 19, Brigar 15, Coragem 17, Tolerância 14, Intimidação 15, Persuasão 13, Físico 15, Resistir a Coerção 16, Resistir a Magia 16, Furtividade 14, Sobrevivência no Ermo 14 · Esquivar 17, Reposicionar 16, Bloquear 16"
  - name: Vulnerabilidades
    desc: "Óleo de Draconídeo. Bomba de Dimerítio: para o fogo e as brasas."
  - name: Imunidades
    desc: "Fogo e congelamento."
  - name: Pode negociar
    desc: "Não fala, mas entende e pode ser convencida. Negociar é a primeira saída."
  - name: Jato de cinzas
    desc: "Com uma ação, cone de 10 m. Defesa ND 16 ou fica cega por 1d6 rodadas."
  - name: Voo
    desc: "Com a ação de movimento, voa 10 m na horizontal ou na vertical, enquanto tiver asas."
  - name: Renascimento
    desc: "Ao morrer, vira cinzas, e nelas fica um ovo ou um filhote. É a mesma fênix, com as memórias."
  - name: Organização
    desc: "Sozinha ou em pares, nas montanhas."
actions:
  - name: Bico
    desc: "ATQ 16. Perfurante. 6d6. CT 1."
  - name: Garras
    desc: "ATQ 16. Cortante. 4d6. Sangramento (50%). CT 2."
  - name: Golpe de asa
    desc: "ATQ 16. Concussão. 3d6. Fogo (50%), Desequilíbrio (25%). CT 1."
loot: "Penas de fênix (1d6), Cinza de fênix (2d6), Essência de fogo (2d6), Pó infundido (1d6), Quinta essência (1d6), Ovo ou filhote de fênix (1)"
```
*Fonte: A Witcher's Journal, p. 108–109.*

---

## 5. Difícil

### Grifo
```statblock
name: Grifo
size: Enorme
type: Híbrido
alignment: "Ameaça: Difícil / Complexo — Recompensa 1200"
ac: 8
hp: 100
speed: "CORR 18 · SALTO 3 (voa)"
traits:
  - name: Atributos
    desc: "INT 1 · REF 10 · DES 10 · CORPO 15 · VEL 6 · EMP 1 · CRI 1 · VON 5 · SORTE 0 · ATORD 10 · EST 50 · FARDO 150 · REC 10 · VIGOR 0"
  - name: Perícias
    desc: "Curta Distância +9, Brigar +7, Esquivar/Escapar +7, Atletismo +7, Consciência +10, Furtividade +4, Sobrevivência no Ermo +8, Resistir a Magia +9, Tolerância +3, Coragem +10"
  - name: Vulnerabilidade
    desc: "Óleo de Híbrido."
  - name: Grito sônico
    desc: "Gasta o turno: todos a até 10 m fazem teste de Atordoamento com -1."
  - name: Investida
    desc: "Se o alvo se afastar mais de 10 m, ataca com garra a -4: 10d6 e empurra 8 m. Se bater em algo, leva dano de colisão como de um cavalo. Ocupa a rodada inteira."
  - name: Voar
    desc: "Voa como movimento. Cai se for atordoado ou levar mais de 10 de dano num golpe; então faz Atletismo ND 16 ou leva dano de queda."
  - name: Selvagem
    desc: "Usa INT 8 para Consciência e Sobrevivência no Ermo."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Organização
    desc: "Sozinho ou em pares, em altas montanhas."
actions:
  - name: Garras
    desc: "Corpo a corpo. 6d6. CT 2."
  - name: Mordida
    desc: "Corpo a corpo. 7d6+2. Sangramento (50%). CT 1."
loot: "Pena de grifo (1d10), Ovo de grifo (1d6/2), Pó infundido (1d6/2)"
```
*Fonte: livro básico, p. 292–293.*

### Aracna
```statblock
name: Aracna
size: Enorme
type: Insectoide
alignment: "Ameaça: Difícil / Complexo — Recompensa 1000"
ac: 20
hp: 90
speed: "CORR 15 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 1 · REF 9 · DES 6 · CORPO 13 · VEL 5 · EMP 1 · CRI 1 · VON 5 · SORTE 0 · ATORD 9 · EST 45 · FARDO 130 · REC 9 · VIGOR 0"
  - name: Perícias
    desc: "Curta Distância +5, Brigar +5, Esquivar/Escapar +8, Atletismo +5, Consciência +6, Furtividade +6, Sobrevivência no Ermo +4, Resistir a Magia +9, Tolerância +5, Coragem +10"
  - name: Vulnerabilidades
    desc: "Óleo de Insectoide. Ponto macio: a traseira tem só 10 de armadura e nenhuma resistência."
  - name: Resistências
    desc: "Metade do dano de sangramento, cortante e perfurante. Imune a veneno."
  - name: Teia
    desc: "Se um inimigo estiver a mais de 8 m, atira teia até 10 m (Atletismo). Quem é atingido fica agarrado até passar num teste ND 16 ou causar 10 de dano à teia."
  - name: Camuflar
    desc: "+10 em Furtividade parada no seu terreno."
  - name: Saltar
    desc: "Salta sem precisar tomar impulso."
  - name: Selvagem
    desc: "Usa INT 6 para Consciência e Sobrevivência no Ermo."
  - name: Organização
    desc: "Sozinha, em pântanos e planícies alagadas. Serve também como rainha das endriúgas."
actions:
  - name: Garras
    desc: "Corpo a corpo. 5d6. Veneno (25%). CT 2."
loot: "Olhos de aracna (1d6/2), Quitina de aracna (1d6), Extrato de veneno (1d6), Veneno de aracna (1d6)"
```
*Fonte: livro básico, p. 296–297.*

### Golem
```statblock
name: Golem
size: Enorme
type: Elemental
alignment: "Ameaça: Difícil / Simples — Recompensa 1200"
ac: 20
hp: 80
speed: "CORR 12 · SALTO 2"
traits:
  - name: Atributos
    desc: "INT 1 · REF 10 · DES 6 · CORPO 13 · VEL 4 · EMP 1 · CRI 1 · VON 4 · SORTE 0 · ATORD 8 · EST — (nunca se cansa) · FARDO 130 · REC 8 · VIGOR 0"
  - name: Perícias
    desc: "Brigar +6, Esquivar/Escapar +4, Atletismo +2, Consciência +8, Furtividade +2, Sobrevivência no Ermo +4, Resistir a Magia +10, Físico +7"
  - name: Vulnerabilidades
    desc: "Óleo de Elemental. Eletricidade: se levar mais de 10 de dano elétrico, faz teste de Atordoamento com -7. Bomba de Dimerítio: perde força de esmagamento e investida e leva -2 em todos os atributos."
  - name: Força de esmagamento
    desc: "Não pode ser aparado e causa dano de ablação dobrado."
  - name: Investida
    desc: "Se o alvo se afastar mais de 10 m, ataca a -4: 10d6 e empurra 8 m."
  - name: Constructo
    desc: "Imune a sangramento, veneno, fogo e magia mental. Não pode ser convencido. Cumpre a ordem recebida para sempre."
  - name: Resistências
    desc: "Metade do dano perfurante e cortante."
  - name: Organização
    desc: "Sozinho, em ruínas ou torres de magos."
actions:
  - name: Soco
    desc: "Corpo a corpo. 8d6. Ablação. CT 1."
loot: "Coração de golem, Runa aleatória, Pó infundido (1d6)"
```
*Fonte: livro básico, p. 298–300.*

### Demônio (fiend)
```statblock
name: Demônio
size: Enorme
type: Relicto
alignment: "Ameaça: Difícil / Perigoso — Recompensa 1500"
ac: 10
hp: 110
speed: "CORR 21 · SALTO 4"
traits:
  - name: Atributos
    desc: "INT 1 · REF 13 · DES 10 · CORPO 15 · VEL 7 · EMP 1 · CRI 1 · VON 9 · SORTE 0 · ATORD 11 · EST 55 · FARDO 150 · REC 11 · VIGOR 0"
  - name: Perícias
    desc: "Brigar +8, Curta Distância +9, Esquivar/Escapar +7, Atletismo +5, Consciência +10, Furtividade +1, Sobrevivência no Ermo +6, Resistir a Magia +10, Tolerância +7, Coragem +10, Físico +10"
  - name: Vulnerabilidades
    desc: "Óleo de Relicto. Bomba de Pó de Lua: não regenera. Audição sensível: bomba ou barulho agudo o deixam desequilibrado."
  - name: Regeneração
    desc: "5 PV por rodada."
  - name: Hipnose (por que é Perigoso)
    desc: "Gasta um turno: quem olha faz Resistir a Magia contra o Lançar Feitiço dele. Se falhar, leva -4 em ataque e defesa contra ele e não enxerga o terreno por 5 rodadas."
  - name: Investida
    desc: "Se o alvo se afastar mais de 10 m, ataca com os chifres a -4: 10d6 e empurra 8 m."
  - name: Massa maciça
    desc: "Imune a Aard e a qualquer efeito de derrubar."
  - name: Selvagem
    desc: "Usa INT 8 para Consciência e Sobrevivência no Ermo."
  - name: Organização
    desc: "Sozinho, em áreas remotas."
actions:
  - name: Garras
    desc: "Corpo a corpo. 6d6+2. CT 2."
  - name: Mordida
    desc: "Corpo a corpo. 7d6. Sangramento (50%). CT 1."
  - name: Chifres
    desc: "Corpo a corpo. 8d6. PA -1. CT 1."
loot: "Olhos de demônio (3), Quintessência (1d10), Esterco de demônio (1d6)"
```
*Fonte: livro básico, p. 300–301.*

### Wyvern
```statblock
name: Wyvern
size: Enorme
type: Draconídeo
alignment: "Ameaça: Difícil / Simples — Recompensa 1000"
ac: 10
hp: 80
speed: "CORR 21 · SALTO 4 (voa)"
traits:
  - name: Atributos
    desc: "INT 1 · REF 10 · DES 10 · CORPO 10 · VEL 7 · EMP 1 · CRI 1 · VON 6 · SORTE 0 · ATORD 8 · EST 40 · FARDO 100 · REC 8 · VIGOR 0"
  - name: Perícias
    desc: "Brigar +7, Curta Distância +8, Esquivar/Escapar +6, Atletismo +8, Consciência +10, Furtividade +6, Sobrevivência no Ermo +9, Resistir a Magia +8, Tolerância +8, Coragem +8"
  - name: Vulnerabilidade
    desc: "Óleo de Draconídeo."
  - name: Voar
    desc: "Voa como movimento. Cai se for atordoado ou levar mais de 10 de dano num golpe; então faz Atletismo ND 16 ou leva dano de queda."
  - name: Cuspir veneno
    desc: "Alvo a até 8 m. 3d6 com Veneno (100%)."
  - name: Resistências
    desc: "Metade do dano perfurante e cortante."
  - name: Selvagem
    desc: "Usa INT 7 para Consciência e Sobrevivência no Ermo."
  - name: Organização
    desc: "Sozinho ou em pares, em montanhas e vales."
actions:
  - name: Garras
    desc: "Corpo a corpo. 6d6. CT 2."
  - name: Mordida
    desc: "Corpo a corpo. 7d6. Veneno (25%). CT 1."
  - name: Espinhos da cauda
    desc: "Corpo a corpo. 5d6+2. Veneno (75%). CT 1."
loot: "Escamas de draconídeo (1d10), Extrato de veneno (1d10), Ovo de wyvern (1d6/2), Olhos de wyvern (1d6/2)"
```
*Fonte: livro básico, p. 306–307.*

### Katakan
```statblock
name: Katakan
size: Médio
type: Vampiro
alignment: "Ameaça: Difícil / Perigoso — Recompensa 1500"
ac: 0
hp: 80
speed: "CORR 30 · SALTO 6"
traits:
  - name: Atributos
    desc: "INT 6 · REF 14 · DES 12 · CORPO 8 · VEL 10 · EMP 3 · CRI 3 · VON 8 · SORTE 0 · ATORD 8 · EST 40 · FARDO 80 · REC 8 · VIGOR 0"
  - name: Perícias
    desc: "Não aparecem no texto convertido do PDF. Conferir no livro, p. 308–309."
  - name: Vulnerabilidades
    desc: "Poção de Sangue Negro. Sob o sol, a regeneração cai para 3. Fogo: dano dobrado. Transferência de sangue: é afetado pelo que estiver no sangue que bebe."
  - name: Regeneração
    desc: "5 PV por rodada."
  - name: Invisibilidade (por que é Perigoso)
    desc: "Fica invisível: +10 em Furtividade e +5 no ataque. Reaparece ao atacar. Mesmo quem o percebe tem -3 para atacar e defender. Yrden o revela."
  - name: Invisível ao escaneamento mágico
    desc: "O medalhão de bruxo não o detecta. Um mago precisa vencer o Resistir a Magia dele para senti-lo."
  - name: Telepatia
    desc: "Fala com a mente de qualquer criatura a até 20 m, como ação livre."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Organização
    desc: "Sozinho, em ruínas, cavernas e perto de cidades."
actions:
  - name: Garras
    desc: "Corpo a corpo. 6d6. Sangramento (50%). CT 2."
  - name: Mordida
    desc: "Corpo a corpo. 7d6+2. Sangramento (100%). CT 1."
loot: "Presas de vampiro (1d6/2), Runa aleatória, Saliva de vampiro (1d6), Itens comuns (1d6)"
```
*Fonte: livro básico, p. 308–309.*

### Alp
```statblock
name: Alp
size: Médio
type: Vampiro
alignment: "Ameaça: Difícil / Perigoso — Recompensa 2000"
ac: 10
hp: 80
speed: "CORR 33 · SALTO 6"
traits:
  - name: Atributos
    desc: "INT 6 · REF 13 · DES 13 · CORPO 10 · VEL 11 · EMP 7 · CRI 5 · VON 7 · ATORD 8 · EST 40 · FARDO 100 · REC 8"
  - name: Perícias (base)
    desc: "Atletismo 23, Consciência 16, Brigar 22, Carisma 17, Coragem 16, Tolerância 15, Intimidação 16, Persuasão 16, Físico 15, Resistir a Coerção 16, Resistir a Magia 17, Sedução 17, Etiqueta Social 14, Furtividade 17, Sobrevivência no Ermo 15, Língua Vampírica 16, Língua (Comum ou Língua Antiga) 15 · Esquivar 22, Reposicionar 23, Bloquear 22"
  - name: Vulnerabilidades
    desc: "Poção de Sangue Negro, fogo, bomba de Pó de Lua (impede forma de névoa e transformação), Óleo de Vampiro."
  - name: Resistências e imunidades
    desc: "Resiste a sangramento e atordoamento. Imune ao escaneamento mágico."
  - name: Disfarce (por que é Perigoso)
    desc: "Com uma ação, vira uma elfa bonita (Percepção Humana ND 16 nota algo estranho) ou um cão ou gato. O disfarce cai se levar dano ou usar habilidade."
  - name: Saliva soporífera
    desc: "Quem é pego desprevenido faz Tolerância ND 16 ou dorme com pesadelos. Em combate, cada contato tira 5 de EST, e quem chega a 0 adormece."
  - name: Drenar sangue
    desc: "Se a mordida causar dano, drena 2d6 PV do alvo e se cura nesse valor. Num alvo adormecido, drena sem precisar morder."
  - name: Explosão sônica
    desc: "Gasta o turno: cone de 6 m. Reposicionar ND 16 ou bloquear com escudo; quem falha leva 5d6 no torso, é empurrado 4 m e fica desequilibrado."
  - name: Forma de névoa
    desc: "Com a ação de movimento, vira névoa e anda 14 m, passando por qualquer fresta."
  - name: Visão noturna superior
    desc: "Não sofre penalidade nem no escuro total."
actions:
  - name: Mordida
    desc: "ATQ 22. Perfurante. 5d6. Perfura armadura melhorado, Drenar sangue, Saliva soporífera, Sangramento (75%). CT 1."
  - name: Garras
    desc: "ATQ 22. Perfurante/cortante. 4d6. Equilibrada, Perfura armadura. CT 2."
loot: "Linfa de abominação (1d6/3), Saliva de alp (1d6), Essência da morte (2d6), Itens comuns (1d6), Dentes de vampiro (1d6/2)"
```
*Fonte: Monsters on the Road, p. 3–4.*

### Bruxa (vampira)
```statblock
name: Bruxa
size: Médio
type: Vampiro
alignment: "Ameaça: Difícil / Perigoso — Recompensa 2000"
ac: 10
hp: 90
speed: "CORR 36 · SALTO 7"
traits:
  - name: Atributos
    desc: "INT 6 · REF 14 · DES 14 · CORPO 11 · VEL 12 · EMP 6 · CRI 5 · VON 8 · ATORD 9 · EST 45 · FARDO 110 · REC 9"
  - name: Perícias (base)
    desc: "Atletismo 22, Consciência 16, Brigar 23, Carisma 13, Coragem 17, Tolerância 16, Intimidação 18, Persuasão 15, Físico 17, Resistir a Coerção 17, Resistir a Magia 18, Sedução 16, Etiqueta Social 14, Furtividade 18, Sobrevivência no Ermo 16 · Esquivar 20, Reposicionar 22, Bloquear 24"
  - name: Vulnerabilidades
    desc: "Óleo de Vampiro, Poção de Sangue Negro (tira a invisibilidade), bomba de Pó de Lua, fogo."
  - name: Resistências e imunidades
    desc: "Resiste a atordoamento, sangramento e veneno. Imune ao escaneamento mágico. Não teme o sol."
  - name: Invisibilidade superior (por que é Perigosa)
    desc: "Com uma ação, fica invisível: +10 em Furtividade e +5 em ataque e defesa; mesmo percebida, mantém +3. Yrden ou Pó de Lua a deixam meio visível (+5 Furtividade, +3 ataque). Um golpe a força a aparecer."
  - name: Drenar sangue
    desc: "Se a mordida causar dano, drena 2d6 PV e se cura nesse valor."
  - name: Explosão sônica
    desc: "Gasta o turno: cone de 6 m. Reposicionar ND 16 ou bloquear com escudo."
  - name: Laços com pássaros
    desc: "Pássaros fazem ninho perto da casa dela. Quem chega a 20 m faz Furtividade ND 18 ou os pássaros a avisam."
  - name: Visão noturna superior
    desc: "Não sofre penalidade nem no escuro total."
  - name: Organização
    desc: "Sozinha, perto de povoados."
actions:
  - name: Mordida
    desc: "ATQ 24. Perfurante. 5d6+3. Perfura armadura melhorado, Drenar sangue, Sangramento (75%). CT 1."
  - name: Garras
    desc: "ATQ 24. Cortante/perfurante. 4d6+4. Perfura armadura, Sangramento (50%). CT 2."
loot: "Linfa de abominação (1d6/3), Sais de Naezan (1d6/2), Sangue de bruxa (1d6), Dentes de vampiro (1d6/2), Essência da morte (2d6), Itens comuns (1d6)"
```
*Fonte: A Witcher's Journal, p. 116–117.*

### Leshen
```statblock
name: Leshen
size: Grande
type: Relicto
alignment: "Ameaça: Difícil / Perigoso — Recompensa 1500"
ac: 16
hp: 110
speed: "CORR 15 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 7 · REF 9 · DES 9 · CORPO 12 · VEL 5 · EMP 4 · CRI 2 · VON 10 · ATORD 10 · EST 55 · FARDO 120 · REC 11"
  - name: Perícias (base)
    desc: "Atletismo 12, Consciência 16, Brigar 16, Coragem 19, Tolerância 17, Criar Hex 17, Intimidação 15, Físico 18, Resistir a Coerção 17, Resistir a Magia 18, Furtividade 18, Sobrevivência no Ermo 17 · Esquivar 16, Reposicionar 12, Bloquear 18"
  - name: Vulnerabilidades
    desc: "Óleo de Relicto, fogo, bomba de Dimerítio (anula o ataque de raízes), bomba de Pó de Lua."
  - name: Resistência e imunidade
    desc: "Metade do dano cortante. Imune a encantamentos mentais."
  - name: Senhor da floresta
    desc: "Manda nos animais e plantas do seu domínio. Antes de chegar a ele, o grupo enfrenta os animais da mata."
  - name: Ataque de raízes
    desc: "Gasta o turno: área de 2 m de raio a até 20 m. Reposicionar ou bloquear ND 17; quem falha leva 6d6 no torso e é empurrado 4 m."
  - name: Totens (por que é Perigoso)
    desc: "Com ao menos um totem, pode drenar a vida das aldeias próximas para se curar e marcar alguém com uma maldição que o faz renascer toda manhã enquanto essa pessoa estiver perto do totem."
  - name: Visão noturna
    desc: "Age com pouca luz sem penalidade."
  - name: Organização
    desc: "Sozinho, em florestas profundas."
actions:
  - name: Garras
    desc: "ATQ 18. Cortante. 7d6. CT 2."
loot: "Resina de leshen (1d6), Fibra de leshen (2d6), Essência cristalizada (1d6/2), Osso de leshen (2d6)"
```
*Fonte: A Witcher's Journal, p. 88–89.*

### Elemental da terra
```statblock
name: Elemental da Terra
size: Enorme
type: Elemental
alignment: "Ameaça: Difícil / Complexo — Recompensa 1500"
ac: 20
hp: 110
speed: "CORR 15 · SALTO 3"
traits:
  - name: Atributos
    desc: "INT 1 · REF 6 · DES 5 · CORPO 13 · VEL 3 · EMP 1 · CRI 1 · VON 9 · ATORD 10 · EST 55 · FARDO 130 · REC 11"
  - name: Perícias (base)
    desc: "Atletismo 9, Consciência 9, Brigar 10, Coragem —, Tolerância 20, Intimidação 11, Físico 22, Resistir a Magia 13, Furtividade 7, Sobrevivência no Ermo 7 · Esquivar 12, Reposicionar 9, Bloquear 14"
  - name: Vulnerabilidades (por que é Complexo)
    desc: "Óleo de Elemental. Bomba de Dimerítio: o enfraquece muito."
  - name: Resistência e imunidades
    desc: "Resiste a fogo. Imune a sangramento, veneno, derrubar, medo, encantamento, doença e coerção."
  - name: Anel de pedras
    desc: "Gasta o turno: salta e, ao cair, faz brotar um anel de pedras pontudas ao redor (defensivo ou explosivo)."
  - name: Lascas de rocha
    desc: "Golpeia o chão e atira lascas de pedra à distância, na velocidade de uma besta. Escudo grande ajuda."
  - name: Organização
    desc: "Sozinho, onde foi invocado. Selvagem, só perto de um lugar de poder da terra."
actions:
  - name: Soco
    desc: "ATQ 14. Concussão. 8d6. Força de esmagamento. CT 2."
loot: "Pedra elemental (1), Meteorito (2d6), Pedra rúnica de Chernobog (1), Gema (1d6/2)"
```
*Fonte: A Witcher's Journal, p. 76–77.*

---

## 6. Ficha em branco (para a IA preencher)

```statblock
name: "{Nome}"
size: "{Pequeno | Médio | Grande | Enorme}"
type: "{Humanoide | Necrófago | Espectro | Fera | Amaldiçoado | Híbrido | Insectoide | Elemental | Relicto | Ogroide | Draconídeo | Vampiro}"
subtype: "{opcional}"
alignment: "Ameaça: {Fácil | Médio | Difícil} / {Simples | Complexo | Perigoso} — Recompensa {valor}"
ac: {armadura}
hp: {PV}
speed: "CORR {VEL×3} · SALTO {CORR÷5}"
traits:
  - name: Atributos
    desc: "INT · REF · DES · CORPO · VEL · EMP · CRI · VON · SORTE · ATORD · EST · FARDO · REC · VIGOR"
  - name: Perícias
    desc: "{lista com +X, ou com base se seguir o formato do Witcher's Journal}"
  - name: Vulnerabilidade
    desc: "{o óleo da categoria + fraqueza tática}"
  - name: "{Habilidade}"
    desc: "{efeito mecânico em uma ou duas frases}"
  - name: Organização
    desc: "{tamanho do grupo e ambiente}"
actions:
  - name: "{Ataque}"
    desc: "{Corpo a corpo ou alcance}. {dano}. {efeito}. CT {n}."
loot: "{componentes com quantidade em dados}"
```
