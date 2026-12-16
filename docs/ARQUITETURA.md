# Como o site da Evorise e do FluxOn funciona por dentro

Este documento explica a arquitetura do site, sem pedir que você saiba programar.
A ideia é você entender as peças e como elas conversam. O código vem depois.

---

## 1. A visão geral: um site estático

O site é **estático**. Isso quer dizer que ele é só um conjunto de arquivos prontos que o servidor entrega do jeito que estão. Ele não tem banco de dados nem login, e não monta nada no servidor.

```
Visitante (celular ou computador)
        │  pede evoriseai.com.br/fluxon/
        ▼
Servidor nginx  ──►  entrega o arquivo fluxon/index.html
        │
        ▼
O navegador do visitante lê o arquivo e faz todo o resto:
desenha a página, roda as animações, busca o three.js, as fontes e o calendário.
```

- **nginx** é o programa servidor. A configuração dele (`nginx.conf`) diz basicamente: "quando pedirem um endereço, entregue o `index.html` daquela pasta".
- **GitHub** guarda o código e o histórico de cada mudança (os commits). Quando uma mudança entra no branch `main`, o site publicado é atualizado.
- **Branch** é uma cópia de trabalho do código. Eu trabalho num branch separado e só junto no `main` quando você pede. É por isso que nada vai ao ar sem você mandar.

### Por que não usar React, Next.js ou WordPress?

Para uma landing page, um arquivo só é:
- mais rápido, porque não carrega um framework inteiro antes de mostrar a página;
- mais barato e mais simples de hospedar;
- mais fácil de entender: tudo está num lugar só.

O custo é que cada página é um arquivo grande. Se o site crescer muito, com várias páginas compartilhando partes, aí vale pensar num framework.

---

## 2. As três linguagens de toda página web

Cada `index.html` tem as três linguagens juntas, uma em cada bloco:

| Linguagem | O que faz | Comparação |
|---|---|---|
| **HTML** | O conteúdo e a estrutura: títulos, textos, botões, as seções. | O esqueleto e os órgãos. |
| **CSS** | A aparência: cores, fontes, tamanhos, posições, o que muda no celular. | A pele e a roupa. |
| **JavaScript (JS)** | O comportamento: o que acontece quando você rola, clica, quando a tela muda de tamanho. | Os músculos e o sistema nervoso. |

A página do FluxOn tem cerca de 1.250 linhas: mais ou menos metade CSS, um terço HTML e o resto JavaScript.

---

## 3. As bibliotecas e serviços externos (o que vem de fora)

Uma **biblioteca** é código pronto, escrito por outras pessoas, que a gente usa em vez de escrever do zero.
Este site usa poucas, de propósito:

### three.js: o 3D do fundo
- **O que é:** a biblioteca mais usada para fazer 3D no navegador. Ela conversa com a placa de vídeo pelo **WebGL**, a tecnologia que o navegador tem para desenhar 3D.
- **Onde aparece:** só nas linhas vermelhas que se mexem atrás da página (e nas roxas da página da Evorise).
- **Como chega:** o navegador baixa a biblioteca do **jsDelivr**, um CDN, quando a página abre. CDN é uma rede de servidores espalhados pelo mundo que entrega arquivos públicos rápido. A versão fica travada em 0.187.0 para nada mudar sozinho.
- **Se falhar** (internet ruim, celular sem WebGL), a página segue normal, só sem o fundo.

### "Curves": a técnica do artifact que você mandou
O artifact de Curves que você mandou não é uma biblioteca separada. Ele mostrou **uma técnica** para fazer linhas 3D 100% suaves usando peças que já vêm **dentro do three.js**:
1. **CatmullRomCurve3** é uma fórmula que passa uma curva suave por uma lista de pontos. A variante "centrípeta" evita bicos e laços estranhos nas curvas. É o que faz a linha ser lisa, sem quinas.
2. **TubeGeometry** transforma essa curva num tubo fininho, como um fio, com centenas de gomos para continuar redondo.
3. **ShaderMaterial** é a "tinta" do fio. Um **shader** é um programinha que roda direto na placa de vídeo, escrito numa linguagem chamada GLSL. Os nossos fazem duas coisas:
   - pintam o fio num degradê do vermelho escuro ao claro;
   - desenham os **pulsos de luz** que correm pelo fio.

   O brilho é **aditivo**: onde dois fios se cruzam, a luz soma e fica mais forte, como luz de verdade.

### Google Fonts: as letras
- **Archivo** nos títulos (larga, firme, com cara de marca) e **Manrope** nos textos (fácil de ler).
- Baixadas do Google quando a página abre. A Evorise usa a **DM Sans**.

### Cal.com: o calendário de agendamento
- **O que é:** um serviço de agendamento, como o Calendly. O seu evento é `evorise-ai-ct3gkx/reuniao`, com Google Meet.
- **Como entra na página:** o **embed**, o código que você copiou do Cal.com, cria um **iframe**: uma janelinha que mostra uma página do Cal.com dentro da nossa.
- **O que eu ajustei:**
  - **Carregamento preguiçoso:** o calendário só começa a carregar quando a pessoa chega perto do fim da página, ou quando clica num botão de agendar. Assim o início abre rápido.
  - **Tema escuro e vermelho FluxOn:** configurados no próprio embed.
  - **Proteção:** se o Cal.com não aparecer em 15 segundos (bloqueador de anúncios, internet ruim), volta o botão "Falar com a gente".

Fora isso, **tudo é código próprio**, sem biblioteca: as cenas de rolagem, as contas de animação, as faixas de recursos e os painéis desenhados com HTML e CSS.

---

## 4. As ideias que fazem os efeitos funcionarem

### 4.1 Tudo é função da rolagem
Esta é a ideia central do site. Nenhum efeito de rolagem "toca sozinho" como um vídeo.
Para cada cena, o JavaScript calcula um número **p**, o progresso, que vai de **0** (a cena começou) a **1** (a cena terminou). A partir desse número ele desenha o estado exato da cena.

Por isso, quando você sobe a página, tudo volta ao contrário, na mesma posição. O efeito está "amarrado" ao dedo, não ao tempo.

### 4.2 A cena "presa" na tela (sticky)
Para a tela parar enquanto o efeito acontece:
- a **seção** é bem mais alta que a tela (2,5 a 3,4 telas de altura);
- dentro dela existe uma **caixa do tamanho da tela** com `position: sticky`, que gruda no topo enquanto a seção passa.

Você continua rolando, mas o que muda é o **p**, não a posição. Quando a seção acaba, a caixa desgruda e a página segue.

```
┌─ seção (3 telas de altura) ─┐
│ ┌─ caixa grudada (1 tela) ┐ │  ← fica parada enquanto você rola
│ │   o efeito acontece     │ │
│ └─────────────────────────┘ │
│                             │  ← "espaço de rolagem" que vira o p de 0 a 1
│                             │
└─────────────────────────────┘
```

### 4.3 O "motor": um laço por quadro
- O navegador desenha a tela cerca de 60 vezes por segundo. O `requestAnimationFrame` é o jeito de pedir: "antes de desenhar o próximo quadro, roda isto".
- Existe **um único laço** para a página toda. Quando você rola, ele marca a página como "suja". No quadro seguinte, cada cena recalcula seu p e se redesenha.
- As **medidas**, como altura das seções, tamanho do celular da IA e largura do trilho, são feitas uma vez e refeitas só quando a tela muda de tamanho de verdade. No celular, a barra de endereço aparecendo e sumindo não refaz as medidas, para a página não pular.

### 4.4 Animar só o que é barato
As animações mexem quase só em duas coisas:
- **transform:** mover, girar, aumentar e diminuir;
- **opacity:** a transparência.

A placa de vídeo faz essas duas sozinha, sem o navegador recalcular a página inteira. É isso que deixa tudo liso no celular.

### 4.5 Curvas de suavização (easing)
Movimento em velocidade constante parece robótico. Por isso o progresso passa por fórmulas que fazem o movimento começar e terminar devagar: `smoothstep` e `ease`. É o mesmo princípio dos apps bem-feitos.

### 4.6 Variáveis do CSS como ponte
- O JavaScript não desenha cada detalhe: muitas vezes ele só escreve um número numa **variável CSS**, como `--p` ou `--on`, e o CSS usa esse número.
- Exemplo: a rota vermelha no mapa da Entrega se desenha conforme o `--on` do card vai de 0 a 1.

---

## 5. Cada efeito, de cima para baixo (página do FluxOn)

| Parte | O que você vê | Como é feito |
|---|---|---|
| **Fundo** | Linhas vermelhas ondulando, pulsos de luz descendo ou subindo com a rolagem, linhas se inclinando com a velocidade do dedo. | three.js: 2 feixes de 9 fios (curva → tubo → shader). A velocidade da rolagem move os pulsos e inclina os feixes. Um feixe é o espelho do outro. |
| **Barra no topo** | Linha vermelha embaixo do menu que enche conforme você desce. | Uma barra que aumenta na horizontal de 0% a 100% da página. |
| **Abertura** | "Opere como uma grande rede…" entrando palavra por palavra. | O JS separa o título em palavras. O CSS faz cada uma subir com um pequeno atraso em relação à anterior. |
| **Do pedido ao lucro** | A frase acende palavra por palavra; as palavras-chave ficam vermelhas. | Cena presa. Cada palavra tem a sua transparência ligada ao p. |
| **Produto** | Os cards das áreas andam para o lado enquanto você desce; o do meio fica de frente e os outros giram e diminuem. | Cena presa. A rolagem vertical vira deslocamento horizontal do trilho. Cada card gira em 3D (perspectiva do CSS) pela distância do centro, e o desenho dentro dele (pedidos, cupons da impressora, rota) se anima pelo `--on`. |
| **IA** | Um celular troca de conversa: IA básica, IA completa, IA do dono. As mensagens aparecem uma a uma. Os três níveis acendem do lado. | Cena presa. O p é dividido em 3 partes, uma por tela. As telas trocam com transparência e zoom, e cada mensagem tem a sua janela de entrada. O celular gira levemente em 3D. |
| **Gestão** | O título aparece; o painel sobe e se monta peça por peça; os números contam até o valor; as barras enchem; o lucro ganha um brilho. | Cena presa. Cada peça do painel tem um momento de entrada. Os números são calculados como "valor final × progresso". |
| **Ficha técnica / Notas / Financeiro** | Os três blocos sobem ao entrar na tela. | `data-rv="up"`: um `--p` por elemento, ligado à posição dele na tela. |
| **Recursos** | Duas faixas de recursos andando em sentidos opostos, mais rápido quando você rola. | O conteúdo é duplicado. Quando a faixa anda uma cópia inteira, volta ao começo sem você perceber, por isso parece infinita. A velocidade soma a da rolagem. |
| **Planos** | Os cards "levantam" do chão em sequência. | `data-rv="stand"`: giro em 3D a partir da base, com um pequeno atraso entre os cards lado a lado. |
| **Agendar** | O calendário do Cal.com. | Embed do Cal.com com carregamento preguiçoso e proteção (seção 3). |

Os "prints" do sistema que aparecem na página (painel de delivery, mesas, cupons da cozinha, caixa, mapa, celular, painel do dono) **não são imagens**. São desenhos feitos com HTML e CSS. Por isso ficam nítidos em qualquer tela, pesam quase nada e podem ser animados por partes.

---

## 6. Celular primeiro

- **Regras por tamanho de tela (media queries):** o CSS tem regras do tipo "se a tela tiver até 860px de largura, faça assim". No celular, por exemplo:
  - os três níveis da IA viram três abas pequenas;
  - o painel do dono mostra só o essencial;
  - os botões ocupam a largura toda.
- **Nada pode ser mais largo que a tela.** Se um único elemento passar da largura (até um brilho invisível), o celular "dá zoom out" na página inteira. Por isso há um corte de segurança nas bordas, e todo teste confere isso.
- **Altura real da tela:** usamos `100svh`, que é a altura visível do celular com a barra de endereço aparecendo. Assim as cenas presas cabem na tela.
- **Efeitos sempre ligados**, mesmo com "reduzir animações" ou economia de bateria, porque no seu celular eles estavam sendo desligados por isso.

---

## 7. Como eu testo antes de te mostrar

- **Playwright** é uma ferramenta que abre um navegador de verdade (Chromium) controlado por código. Com ela eu:
  - abro a página em vários tamanhos: celular pequeno (360px), celular (390px), tablet (768px) e computador (1440px);
  - rolo até pontos exatos de cada cena e tiro prints, que são os que eu te mando;
  - confiro que não há erros, que a página não escapa para o lado, que as cenas voltam ao subir e que os botões levam ao calendário.
- Esses testes ficam só comigo; não vão para o site.
- A rede do ambiente onde eu trabalho bloqueia o jsDelivr e o Cal.com. Por isso, nos testes, eu sirvo o three.js de uma cópia local e simulo o calendário. O calendário real só dá para ver depois de publicar.

---

## 8. Glossário rápido

- **Branch:** cópia de trabalho do código. O `main` é a que vai ao ar.
- **CDN:** rede de servidores que entrega arquivos públicos rápido (jsDelivr, Google Fonts).
- **Commit:** uma "foto" salva de uma mudança no código, com descrição.
- **Easing:** fórmula que deixa o movimento natural, começando e terminando devagar.
- **Embed / iframe:** um pedaço de outro site mostrado dentro do nosso.
- **Media query:** regra do CSS que vale só para certos tamanhos de tela.
- **Shader:** programinha que roda na placa de vídeo e decide a cor de cada ponto.
- **Sticky:** elemento que gruda na tela enquanto a seção dele passa.
- **WebGL:** a tecnologia do navegador para desenhar 3D com a placa de vídeo.

---

## 9. Por onde começar a estudar

1. HTML e CSS básicos: abra `fluxon/index.html` e procure os comentários `/* ───── 1. Abertura` até `8. Agendar`. Cada parte da página tem o seu bloco.
2. Responsividade: procure `@media` no CSS e compare com o que muda no celular.
3. JavaScript: leia o bloco que começa com "Rolagem: cada cena lê o quanto já foi rolada". As funções `rFluxo`, `rMods`, `rIa` e `rGest` são as cenas.
4. 3D: o último bloco (`type="module"`) é o fundo em three.js. O site oficial (threejs.org) tem exemplos de `CatmullRomCurve3` e `TubeGeometry`.
