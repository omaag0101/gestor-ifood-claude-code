# O Portal do Parceiro na prática

Anotações de quem operou uma hamburgueria real pelo Portal com o Claude in Chrome (novembro e dezembro de 2026). A interface do iFood muda com frequência: confira na tela antes de agir.

## Endereços úteis
- Minhas promoções: `https://portal.ifood.com.br/promotions/my-promotions` (abas "Todas as promoções" e "Itens com promoção").
- Criar promoção: `https://portal.ifood.com.br/promotions` (Entrega com desconto, Cupons, Promoções em itens, Campanha Inteligente).
- Campanha sazonal (Black Friday, Dobradinha etc.): `https://portal.ifood.com.br/promotions/sazonal`.
- Promoções pagas pelo iFood: `https://portal.ifood.com.br/promotions/sponsored_by_ifood`.
- Desempenho: `https://portal.ifood.com.br/performance-v2/sales`. Algumas abas (Cardápio, Operação, Clientes) só abrem clicando no link da aba, não pelo endereço direto.
- Cardápio: `https://portal.ifood.com.br/menu/list`.
- Pedidos e detalhamento financeiro de cada pedido: `https://portal.ifood.com.br/orders`.

## Quem paga cada promoção
- Em "Promoções subsidiadas", as dezenas de promoções "PS - Tudo com X% OFF / Tudo por R$ X" mostram "Subsídio do iFood: 100% do valor do desconto". Não custam nada para a loja.
- Campanhas sazonais costumam ser divididas: na Black Friday "Tudo até 80% OFF", a loja pagava R$ 10 por pedido e o iFood cerca de R$ 4. Elas entram automaticamente em todos os itens elegíveis da faixa de preço (por exemplo, de R$ 20 a R$ 85).
- Confira no pedido: Pedidos > abrir pedido > Detalhamento financeiro, em "Promoção incentivada pela loja" e "Promoções incentivadas por outros". Um pedido sem promoção não tem cobrança de frete da Entrega Parceira. Se aparecer "Frete da Entrega Parceira" no aplicativo Gestor, ele vem de uma promoção de entrega paga pela loja.

## Promoções em cascata (somadas no mesmo pedido)
- Para tirar um item de uma promoção paga pela loja: Minhas promoções > Itens com promoção > clicar no item > na linha da promoção, "Retirar item" > confirmar. Leva alguns minutos para valer no app.
- A promoção de entrega de uma campanha sazonal ("Entrega Grátis até 3km") vale para a loja toda e **não dá para tirar por item**.
- **Públicos não se separam totalmente**: o cupom aceita "todos", "otimizados", "novos" ou "novos e perdidos"; a Entrega com desconto aceita "todos", "novos" ou "perdidos", e "perdidos" inclui quem nunca pediu. A Entrega com desconto não tem horário. Por isso, não dá para impedir que um mesmo pedido use cupom e frete grátis. Se a soma não couber na margem, fique só com um dos dois.

## Entrega com desconto (frete grátis)
- Criar: Promoções > Entrega com desconto > público > "Definir o valor máximo de entrega" ou "Definir um pedido mínimo" > valor do frete (lista de R$ 4,99 a R$ 15,99) > Criar promoção.
- Criar com as mesmas configurações de uma promoção encerrada reativa a antiga.

## Sair de promoções e campanhas
- Cupom: Minhas promoções > clicar no cupom > "Sair da promoção" > escolher o motivo > "Sim, quero sair".
- Campanhas como a "Dobradinha 12/12" podem inscrever a loja automaticamente (aviso no sino de notificações). O aviso diz que só dá para sair **a partir do primeiro dia da campanha**. Anote a data e saia nesse dia, se não quiser participar.

## Cardápio
- Reordenar: Cardápio > Reordenar > clicar no número à esquerda e digitar a nova posição > Enter > Salvar. Clicar no nome da categoria abre a ordem dos itens dela.
- O mesmo **produto** pode estar em mais de uma categoria: na categoria nova, "Adicionar produto" > Produto simples > buscar o produto existente > preço. A oferta nova é separada, e o item original e o histórico dele continuam onde estavam.
- **Combos não aparecem nessa busca**: para levar um combo a outra categoria seria preciso duplicar, e isso zera o histórico. Prefira subir a categoria de combos e ordenar os combos do mais barato ao mais caro.
- Categoria pausada aparece com o botão "Ativar".

## Sinais do funil (exemplo real)
- 166 visitas em 7 dias, 22,9% de visualização, 12% de sacola, 4,8% de conclusão. Os dois degraus que mais perdiam: visita → visualização (topo do cardápio) e revisão → concluído (o cliente vê frete e total). Isso pede isca barata no topo e frete grátis, não anúncio.

## Cuidados com automação
- Clique por referência (`find` / `ref`) é mais confiável que coordenada; diálogos de confirmação mudam de lugar.
- Extrair texto com `javascript_tool` (por exemplo, a lista de promoções de um item) economiza muito em relação a capturas de tela.
- Ferramentas de permissão do Claude Code podem bloquear cliques de gasto ou de saída de promoção. Não contorne: peça ao usuário para clicar ou para aprovar de forma explícita.
