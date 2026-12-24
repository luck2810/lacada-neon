# Arquitetura e direção — Laçada Neon

## Estrutura

Laçada Neon permanece como uma experiência estática de navegador, com um único `index.html`, Canvas 2D, CSS embutido e Web Audio API para efeitos responsivos. A trilha instrumental fica em `public/lacada-neon-theme.mp3` e é reproduzida por um elemento de áudio em loop após a primeira interação, respeitando o botão de som e as políticas de autoplay do navegador. O projeto não usa backend, banco, login ou dependências externas para executar o jogo.

## Movimento visual

A direção é **arcade synthwave de cockpit**, com contraste alto, formas geométricas legíveis e brilho controlado. O fundo combina gradientes radiais, grade pontilhada e vinheta para dar profundidade sem competir com o rastro do jogador.

Os princípios são: cada tipo de entidade tem uma silhueta própria; o brilho acompanha a importância da ação; o rastro é o elemento de ligação entre movimento e pontuação; e os efeitos de impacto devem ser curtos, claros e satisfatórios.

A paleta usa violeta profundo como espaço negativo, turquesa para o cometa e o rastro, rosa para perigo e chefes, amarelo para recompensa e gelo/verde para estados especiais. A assinatura visual é o **anel de energia quebrado**, repetido no cometa, nos inimigos e nos impactos.

A tipografia existente Unbounded continua nos menus e no HUD, com texto curto, espaçado e direto. Botões usam formas arredondadas, borda luminosa e estados de foco visíveis. As animações têm pulso, rotação e partículas, mas respeitam `prefers-reduced-motion`.

## Marca

Laçada Neon se posiciona como um arcade de reflexo e desenho de rotas: rápido, brilhante e fácil de começar, mas com domínio baseado em risco e combo. A personalidade é elétrica, ousada e recompensadora.
