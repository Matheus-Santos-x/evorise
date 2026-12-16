# Evorise e FluxOn: memória do projeto

Este arquivo é a memória do projeto para o Claude. Ele é lido no começo de cada sessão neste repositório.
A explicação completa, escrita para o dono aprender, está em `docs/ARQUITETURA.md`.

## Com quem você está falando

- O dono do projeto escreve em português, muitas vezes por áudio transcrito. Responda sempre em português, em linguagem simples.
- O dono está aprendendo arquitetura e depois vai aprender código: quando entregar algo, explique o que foi feito e por quê, não só "está pronto".
- O dono gosta de ver o resultado: mande prints (celular e computador) antes de pedir para publicar.

## O que é este repositório

Site estático, sem framework e sem etapa de build. Cada página é um único arquivo HTML com o CSS e o JavaScript dentro.

```
index.html          Página da Evorise (a empresa). Mostra só o FluxOn e "Mais soluções em breve".
fluxon/index.html   Landing page do FluxOn (o sistema para restaurantes). É a página principal do trabalho.
nginx.conf          Servidor que publica os arquivos (evoriseai.com.br).
docs/ARQUITETURA.md Explicação da arquitetura para o dono.
```

O sistema FluxOn em si (front e back-end) fica em outro repositório, privado, do mesmo dono. Ele serviu de fonte para os textos da página. Não copie preços nem dados internos de lá para este repositório: tudo aqui é público.

## Como publicar

- Trabalhe num branch `claude/...`, faça o commit e mande o branch para o GitHub.
- Só suba para o `main` quando o dono pedir ("sobe no main", "publica no main", "manda para o main"). Subir no main coloca o site no ar.
- Antes de subir: `git fetch origin main`. Se o dono editou algo direto no GitHub, junte as mudanças e mantenha a edição dele.

## Regras do dono (não quebrar)

- Não mencionar integração com iFood: ainda não existe.
- Não prometer duração da demonstração (ela leva de 45 a 60 minutos). Usar: "Numa apresentação rápida, você vê o fluxo completo, do pedido ao caixa, e tira todas as dúvidas."
- Título principal: "Opere como uma grande rede, desde o primeiro dia." (nunca "Gestão de restaurante com precisão de grande rede").
- Logo só em texto: Flux<b>On</b>, sem o símbolo de infinito.
- Tema escuro em tudo, paleta vermelha (#E5484D; botões #D62828; fundo #0B0A0B).
- Todo botão "Agendar demonstração" / "Falar com a gente" leva para `#agendar` (o calendário no fim).
- Planos sem preço na página, a menos que o dono peça.
- O celular vem primeiro: a maioria dos clientes vê pelo celular. Tudo o que existe no computador tem que funcionar igual ou melhor no celular.
- Os efeitos ficam sempre ligados, inclusive com "reduzir animações" ou economia de bateria (pedido do dono, porque no celular dele os efeitos sumiam).
- Quando o dono aponta só algumas partes para mudar, mexa somente nelas.
- Já removidos a pedido: a fita vermelha girando no topo, o card "Pedido 1051" fixo no canto, o painel de delivery que subia no início.
- O dono aprovou e quer manter: as linhas vermelhas do fundo, "Do pedido ao lucro" acendendo palavra por palavra, o trilho lateral do Produto, a conversa no celular da IA, a Gestão montando o painel peça por peça, Recursos, Planos e o final com o calendário.

## Fatos do produto (vindos do sistema real)

Cada plano inclui tudo do anterior.
- Essential: IA básica no WhatsApp (recebe o cliente, manda o cardápio, chama um atendente). Delivery com app próprio e Pix, pedidos em Kanban, salão (mesas, QR Code, comandas, reservas, rodízio), caixa e PDV, impressão automática por estação, app dos entregadores, nota fiscal opcional, avaliações, central do cliente, app do dono com sugestões semanais da IA.
- Advanced: IA completa no WhatsApp 24h (monta o pedido e lança no sistema), rastreio do entregador no mapa, fidelidade, CRM, vale-presente, agendamento de pedidos, cardápio com IA, estoque, recuperação de carrinho.
- Executive: IA do dono (responde por texto ou áudio sobre o negócio), relatórios, custos (fichas técnicas, compras, despesas, lucro real), campanhas, vale-funcionário, painel de ROI.
- Multiunidade: tudo do Executive para várias lojas e franquias.
- No sistema, delivery tem tela própria (Gestão de Delivery); salão e balcão ficam na área Mesas. Não dizer "uma tela para a operação inteira".

## Arquitetura da página do FluxOn (resumo)

- Bibliotecas externas: three.js 0.187.0 (pelo CDN jsDelivr, só para o fundo 3D), Google Fonts (Archivo e Manrope), Cal.com embed (calendário). O resto é HTML, CSS e JavaScript puros.
- Fundo: `<canvas class="bg-3d">` fixo atrás da página. Dois feixes de 9 fios: CatmullRomCurve3 centrípeta, depois TubeGeometry, depois ShaderMaterial próprio com brilho aditivo. Os pulsos de luz andam com a velocidade da rolagem (desce, descem; sobe, sobem) e os fios se inclinam com ela.
- Cenas presas na tela: a seção é alta (240 a 340vh) e tem dentro uma caixa `position:sticky; top:0; height:100svh`. O JavaScript calcula o progresso `p` de 0 a 1 de cada seção e desenha tudo a partir dele, então subir a página desfaz o efeito.
  - `#fluxo`: palavras acendendo.
  - `#produto`: trilho horizontal, com os cards girando em 3D conforme a distância do centro.
  - `#ia`: o celular troca de tela e as mensagens aparecem.
  - `#gestao`: título, depois o painel sobe e se monta peça por peça, com números contando.
- Um único laço `requestAnimationFrame` com a flag `dirty`. As medidas (`medir()`) rodam no load, quando as fontes carregam e quando a tela muda de tamanho. No celular, a barra de endereço aparecendo não remede.
- `[data-rv]`: elementos que entram com a rolagem pela variável CSS `--p` (variantes `up`, `zoom`, `stand`).
- Recursos: duas faixas infinitas (conteúdo duplicado) que aceleram com a rolagem.
- Cal.com: `CAL_LINK = 'evorise-ai-ct3gkx/reuniao'`, namespace `reuniao`, tema escuro, cor `#E5484D`. Só carrega perto do fim (IntersectionObserver) ou no clique de um botão de agendar. Se não carregar em 15 s, volta o botão "Falar com a gente".
- A página da Evorise (`index.html`) usa a mesma técnica de fios, em roxo (#7B4FA6).

## Armadilhas já encontradas

- Qualquer elemento mais largo que a tela faz o celular dar zoom out na página inteira. Use `overflow-x:clip` e corte os brilhos. Depois de mudar o layout, confira se `innerWidth` é igual à largura do aparelho.
- `overflow-x:hidden` no `body` quebra o `position:sticky` em alguns navegadores: no body, só `overflow-x:clip`.
- Mexer só em `transform` e `opacity` nas animações; é o que o celular anima liso.
- Meça posições pela cadeia de `offsetTop` (função `topo`), não pelo `getBoundingClientRect` de um elemento que você mesmo transforma.

## Como testar

- O Playwright e o Chromium já vêm instalados. Rode com `--enable-unsafe-swiftshader --use-angle=swiftshader` para o WebGL funcionar.
- O CDN jsDelivr e o Cal.com são bloqueados na rede da sessão:
  - three.js: sirva o arquivo de um `npm install three@0.187.0` local, com `page.route` para `three.module.js` e `three.core.js`.
  - Cal.com: simule o `embed.js`.
- Teste em 360x740, 390x844 (com `isMobile: true`), 768x1024 e 1440x900. Em cada tamanho:
  - nenhum erro no console;
  - nenhuma rolagem lateral;
  - as cenas voltam ao subir a página;
  - o clique em "Agendar demonstração" leva ao `#agendar`.
