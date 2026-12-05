# Gestor de iFood para Claude Code

**Um gestor de iFood de graça, que trabalha dentro do seu computador.**

Esta é uma skill (um pacote de conhecimento e instruções) para o [Claude Code](https://claude.com/claude-code), a inteligência artificial da Anthropic que mexe no computador por você. Com ela instalada, o Claude Code passa a agir como um **gestor de loja do iFood**: entra no Portal do Parceiro pelo seu Google Chrome, analisa os números da loja, encontra o que está travando as vendas e aplica as melhorias, sempre com a sua aprovação.

Feito para **lojistas e empresários brasileiros do iFood** de qualquer tipo de comida: pizzaria, hamburgueria, açaí, doceria e confeitaria, marmitaria, salgados, comida japonesa, comida baiana e regional, adega e restaurantes em geral.

---

## A ideia por trás do projeto

Contratar gestor ou consultoria de iFood custa caro, e muitos donos de loja pequena não têm esse dinheiro, justamente quando a loja mais precisa vender.

O conhecimento que esses gestores usam está, em grande parte, espalhado em vídeos públicos no YouTube. O problema é que ninguém tem tempo de assistir a dezenas de horas de vídeo e depois aplicar tudo na própria loja.

Este projeto resolve isso:

1. **Assistimos e transcrevemos 1200 vídeos** em português sobre gestão de iFood e delivery: canal oficial iFood para Parceiros, mentores e donos de loja que mostram os números reais.
2. **Organizamos tudo numa base de conhecimento**, por tema, com o vídeo e o minuto de onde saiu cada regra. Nada foi inventado.
3. **Testamos operando uma loja real** pelo Portal do Parceiro e anotamos onde fica cada coisa, o que funciona e as armadilhas.
4. **Transformamos isso em instruções** para o Claude Code agir como o gestor: diagnosticar, propor, aplicar e medir.

O objetivo é que qualquer dono de loja tenha acesso a uma gestão de qualidade, sem depender de pagar caro por isso. O projeto é gratuito e aberto.

---

## Para que serve

| O que ele faz | Exemplo |
|---|---|
| **Diagnóstico completo da loja** | Lê visitas, conversão, pedidos, ticket médio, cancelamentos, horário cumprido e avaliações, e compara com números de referência ("sua conversão é 4,8%; o saudável é 10–12%"). |
| **Descobre onde o cliente desiste** | Funil visitas → viu algum item → sacola → pedido: mostra em que degrau a loja perde mais gente. |
| **Arruma o cardápio** | Ordem que vende mais (item barato de entrada no topo, combos depois, bebidas no fim), nomes que aparecem na busca, descrições e fotos. |
| **Cuida das promoções** | Separa o que o iFood paga do que sai do seu bolso, encontra **promoções em cascata** (cupom + frete grátis + campanha no mesmo pedido) e tira os itens de margem apertada. |
| **Frete grátis e cupons** | Cria, ajusta e avisa quando os dois podem se somar no mesmo pedido. |
| **Precificação** | Ficha técnica, CMV, markup, taxas do iFood por dentro do preço, preço de combo e **comparação com as lojas próximas** do mesmo tipo. |
| **Diz quando anunciar** | Anúncios, Campanha Inteligente e Hits: quando vale a pena e quando ainda é jogar dinheiro fora. |
| **Recompra** | Clientes sumidos, favoritos, Clube iFood e o que fazer para o cliente voltar. |
| **Campanhas do iFood** | Avisa sobre campanhas em que a loja foi inscrita automaticamente e quanto elas custam por pedido. |

---

## O que vem no pacote

| Arquivo | O que tem |
|---|---|
| `skills/gestor-ifood/SKILL.md` | O "cérebro" do gestor: roteiro de diagnóstico, ordem das ações e regras de segurança. |
| `references/BASE_GESTAO_IFOOD.md` | Base de conhecimento em 12 temas: algoritmo e visibilidade, funil, cardápio, fotos, preço e margem, promoções, anúncios, avaliações e Super, operação, logística, recompra e Clube, hamburgueria. |
| `references/NICHOS.md` | Regras por tipo de loja: pizzaria, hamburgueria, açaí, doceria e confeitaria, marmitaria, salgados, japonesa, e como pesquisar um nicho que não está na base. |
| `references/PRECIFICACAO.md` | Como calcular o preço certo e comparar com os vizinhos. |
| `references/PORTAL_NA_PRATICA.md` | Onde fica cada coisa no Portal do Parceiro e as armadilhas encontradas na prática. |
| `references/FONTES.md` | Os 79 vídeos usados, com canal, data e nota de utilidade. |
| `MINHA_LOJA.exemplo.md` | Modelo para você preencher com os dados e as regras da sua loja. |
| `gestor-ifood.zip` | Tudo isso num arquivo só, pronto para instalar. |

---

## O que você precisa
1. **Claude Code** instalado (app para Windows/Mac ou terminal): https://claude.com/claude-code. Precisa de uma assinatura do Claude.
2. **Google Chrome** com a extensão **Claude in Chrome**, conectada à mesma conta do Claude.
3. Estar **logado no Portal do Parceiro** do iFood (https://portal.ifood.com.br) nesse Chrome.

## Como instalar (5 minutos)
1. Baixe o arquivo **`gestor-ifood.zip`** desta página (clique nele e depois em **Download**).
2. Descompacte (botão direito > "Extrair tudo", ou pelo WinRAR).
3. Copie a pasta **`gestor-ifood`** para a pasta de skills do Claude Code:
   - **Windows:** `C:\Users\SEU_USUARIO\.claude\skills\gestor-ifood`
   - **Mac/Linux:** `~/.claude/skills/gestor-ifood`
   
   Se a pasta `skills` não existir, crie.
4. Dentro da pasta, faça uma cópia de `MINHA_LOJA.exemplo.md` com o nome **`MINHA_LOJA.md`** e preencha: nome da loja, tipo de comida, cidade, horário, o que a cozinha não faz e quais itens têm margem apertada.
5. Abra o Claude Code e peça.

## Como usar
Fale com o Claude Code em português normal. Exemplos:

- "Faz um diagnóstico completo da minha loja no iFood."
- "Por que minha loja não está vendendo?"
- "Tem promoção se somando no mesmo pedido? Quanto estou perdendo?"
- "Organiza meu cardápio de pizzaria do jeito que mais vende."
- "Compara o preço das minhas pizzas com as pizzarias perto de mim."
- "Calcula o preço certo do meu combo, com as taxas do iFood."
- "Vale a pena entrar na Campanha Inteligente agora?"
- "Cria frete grátis de até R$ 10 sem somar com o cupom."

Ou digite **`/gestor-ifood`**.

**Dica:** peça uma mudança por vez e meça o resultado depois de 7 e 14 dias. As mudanças levam de 2 dias a 1 semana para aparecer nos números.

---

## Segurança: você continua no controle
- O Claude **mostra o que vai mudar, de quanto para quanto e por quê**, e só aplica depois do seu "sim".
- **Nunca digita senha**, dados de banco ou de cartão, e não aceita contratos ou termos em seu nome.
- Ações que **gastam dinheiro** (cupom, frete pago pela loja, campanha, anúncio) só acontecem quando você pede com valor e público definidos; senão, o clique final fica com você.
- **Não duplica itens** para fugir de promoção, porque isso zera o histórico de vendas do item.
- Tudo o que ele muda fica anotado no seu `MINHA_LOJA.md`.

## Avisos importantes
- **Projeto independente, sem ligação com o iFood.** iFood é marca do iFood.
- As regras do iFood (comissões, Hits, Super, anúncios, telas do Portal) **mudam com frequência**. A base indica o que pode estar desatualizado, e o gestor confere na tela antes de agir.
- A base cobre melhor hamburgueria, pizzaria, açaí, doceria, marmitaria e salgados. Para comida baiana, adega, padaria e outros, ele usa as regras gerais e pesquisa as lojas da sua região na hora.
- É uma ferramenta de apoio. As decisões finais sobre a sua loja são suas.

## Créditos
O conhecimento é um resumo, com citação, de vídeos públicos de criadores brasileiros como **iFood para Parceiros**, **Lucas Siqueira**, **João Pedro Gonçalves**, **Raphael Silva**, **Israel Sousa**, **Delivery Sem Filtro** e outros listados em `FONTES.md`. Assista aos vídeos originais: eles têm muito mais detalhe.

## Contribua
Tem uma loja e descobriu algo que funciona? Abra uma *issue* ou um *pull request* com a regra nova (de preferência com a fonte), uma tela do Portal que mudou, ou o resultado que você teve. Contribuições de nichos ainda pouco cobertos (comida baiana e regional, adega, padaria, japonesa) são muito bem-vindas.

## Licença
MIT: use, copie, modifique e compartilhe à vontade. Veja `LICENSE`.
