<p align="center">
  <img src="capa-ballx-bling.png" alt="BALLX + Bling" width="720">
</p>

# Manual da Integração BALLX + Bling

**Para lojistas que usam o Bling e querem vender na [ballx.store](https://ballx.store)**, o marketplace do esporte.

Com a integração, você **não cadastra nada à mão na BALLX**: os produtos, preços, fotos e estoque vêm do seu Bling, e cada venda feita na ballx.store entra no seu Bling como pedido de venda, já com o estoque baixado.

---

## Sumário

1. [Como funciona](#1-como-funciona)
2. [Antes de começar](#2-antes-de-começar)
3. [Conectar o Bling (1 clique)](#3-conectar-o-bling-1-clique)
4. [Escolher o depósito](#4-escolher-o-depósito)
5. [Sincronizar os produtos](#5-sincronizar-os-produtos)
6. [Como os produtos aparecem na BALLX](#6-como-os-produtos-aparecem-na-ballx)
7. [Vendas: o pedido no seu Bling](#7-vendas-o-pedido-no-seu-bling)
8. [Cancelamento e devolução](#8-cancelamento-e-devolução)
9. [Últimas atividades: acompanhe tudo](#9-últimas-atividades-acompanhe-tudo)
10. [Permissões que a BALLX pede ao Bling](#10-permissões-que-a-ballx-pede-ao-bling)
11. [Desconectar](#11-desconectar)
12. [Perguntas frequentes](#12-perguntas-frequentes)
13. [Suporte](#13-suporte)

---

## 1. Como funciona

```
   SEU BLING                                   BALLX.STORE
 ┌────────────┐   produtos, preço, fotos,   ┌──────────────┐
 │            │   cor/tamanho, estoque  ──► │  sua loja na │
 │  produtos  │                             │    BALLX     │
 │  estoque   │                             │              │
 │  pedidos   │ ◄──  pedido pago + cliente  │  comprador   │
 │            │      + baixa de estoque     │  paga aqui   │
 └────────────┘                             └──────────────┘
```

- **O Bling continua sendo o seu sistema.** Você cuida de produtos, preços e estoque lá, do jeito que já faz.
- **A BALLX é um reflexo do seu Bling.** O que muda no Bling aparece na BALLX.
- **O pagamento acontece na ballx.store.** O Bling recebe o pedido já pago, para você separar e enviar.

---

## 2. Antes de começar

Você precisa de:

- ✅ Conta de **vendedor aprovada** na ballx.store
- ✅ Conta no **Bling** com os seus produtos cadastrados
- ✅ Nos produtos do Bling, de preferência: **preço, estoque, peso, medidas (largura, altura e comprimento) e marca**

> 💡 Peso e medidas são usados para calcular o **frete** no checkout da BALLX. Se faltarem, o produto entra do mesmo jeito, e a BALLX avisa você para completar.

**Você não precisa configurar token, chave ou senha de API.** A conexão é feita pela tela oficial de autorização do Bling.

---

## 3. Conectar o Bling (1 clique)

1. Entre na ballx.store e abra **Painel do vendedor → Integração**.
2. No cartão **Bling**, clique em **"Usar esta"**.
3. Clique em **"Conectar meu Bling"**.
4. Você vai para a **tela do próprio Bling**. Entre com a sua conta, se pedir.
5. Confira as permissões e clique em **Autorizar**.
6. Pronto: você volta para a BALLX com a mensagem **"Conectado. A autorização é renovada sozinha."**

> 🔒 A BALLX **nunca vê a sua senha do Bling**. Quem pede a senha é o próprio Bling, na tela dele. A BALLX recebe só uma autorização, que você pode cancelar quando quiser.

---

## 4. Escolher o depósito

Logo depois de conectar, aparece o campo **"De qual depósito sai o estoque da BALLX"**:

| Opção | Quando usar |
|---|---|
| **Soma de todos os depósitos** | Você tem um depósito só, ou quer vender tudo o que tem |
| **Um depósito específico** | Você separa um estoque só para o online, por exemplo |

Escolha e clique em **Salvar**.

---

## 5. Sincronizar os produtos

- **Automático:** a BALLX busca no seu Bling, **de hora em hora**, os produtos novos e alterados, e atualiza o estoque.
- **Na hora:** clique em **"Sincronizar agora"** no painel de Integração. A BALLX busca tudo enquanto você espera e mostra quantos produtos foram atualizados.

> ⏱️ Para não estourar o limite de uso do Bling, o botão **"Sincronizar agora"** fica disponível de 2 em 2 minutos.

Na primeira sincronização de uma loja grande, as fotos podem levar alguns minutos para aparecer todas.

---

## 6. Como os produtos aparecem na BALLX

### Variações (cor e tamanho)
As variações do Bling viram as **opções que o comprador escolhe** na página do produto:

| No seu Bling | Na BALLX |
|---|---|
| Cor + Tamanho | O comprador escolhe a cor e o tamanho |
| Só cor (boné, meia...) | O comprador escolhe a cor |
| Só tamanho | O comprador escolhe o tamanho |
| Sem variação | Produto simples, sem escolha |
| Outros detalhes (Material, Gola, Modelo...) | Aparecem na aba **"Informação adicional"** |

Só aparecem as opções **que têm estoque**. Quando uma cor ou tamanho acaba no Bling, ela some da BALLX.

### O que vem do Bling
- Nome, descrição e **preço**
- **Fotos**
- **Estoque** (de cada cor e tamanho)
- **Peso e medidas**, usados no frete
- **Marca**
- Categoria (a BALLX encaixa o produto na categoria esportiva certa)

### Marcas
A ballx.store é uma loja **de esporte**. Produtos de marcas esportivas são publicados direto. Uma marca que a BALLX ainda não conhece passa por uma **avaliação rápida** antes de aparecer.

### Produto travado para edição
Produtos que vêm do Bling **não podem ser editados no painel da BALLX**. É de propósito: assim o Bling e a BALLX nunca ficam diferentes.

> ✏️ Quer mudar preço, foto ou descrição? **Mude no Bling.** A alteração chega na BALLX na próxima sincronização, ou na hora, com "Sincronizar agora".

---

## 7. Vendas: o pedido no seu Bling

Quando um cliente compra e o pagamento é confirmado na ballx.store:

1. O pedido é criado no seu Bling, em **Vendas → Pedidos de venda**, na mesma hora.
2. O **número da loja virtual** fica como **`BALLX-número do pedido`**, para você achar fácil.
3. O pedido já vem com o **cliente** (nome, CPF, e-mail e telefone), o **endereço de entrega**, os **itens com a cor e o tamanho certos**, o **valor do frete** e uma observação com o número do pedido da ballx.store.
4. O **estoque é baixado no Bling na hora**, no depósito que você escolheu.

Depois é com você: separar, emitir a nota e enviar, como faz com qualquer venda.

> 🔁 Se o Bling estiver fora do ar no momento da venda, **o pedido não se perde**: a BALLX tenta de novo sozinha, várias vezes, até entrar.

---

## 8. Cancelamento e devolução

Na BALLX, **o cancelamento não é automático**. Ele segue os **Termos e Condições** da plataforma:

- O comprador fala com você (o vendedor) e pede o cancelamento.
- O cancelamento com devolução do dinheiro acontece **quando o comprador envia o produto de volta**.
- Quando o pedido é marcado como **Cancelado** ou **Reembolsado** na BALLX, a integração **devolve o estoque no Bling** e **cancela o pedido lá também**.

---

## 9. Últimas atividades: acompanhe tudo

No painel **Integração**, a área **Últimas atividades** mostra tudo o que a integração fez:

| Cor | O que significa | Exemplo |
|---|---|---|
| 🟢 Verde | Deu certo | *"Pedido enviado ao sistema."*, *"Estoque baixado no Bling."* |
| 🟡 Amarelo | Deu certo, mas falta você completar algo | *"Produto sem medidas: entrou na loja, mas complete no seu sistema para o frete ficar exato."* |
| 🔴 Vermelho | Não deu certo, e o motivo está escrito | *"O Bling respondeu com erro... Motivo: ..."* |

Quando aparece um **erro**, a própria mensagem diz o motivo, e a BALLX **tenta de novo sozinha**.

---

## 10. Permissões que a BALLX pede ao Bling

A BALLX pede **só o necessário** e **nunca apaga nada** no seu Bling.

| Permissão | Para quê |
|---|---|
| Produtos | Ler os seus produtos e variações |
| Categoria de Produtos | Ler as categorias |
| Controle de Estoque | Ler o saldo de estoque |
| Depósitos de Estoque | Listar os depósitos para você escolher |
| Clientes / Gerenciar Clientes | Cadastrar o comprador antes de criar o pedido |
| Pedidos de Venda / Gerenciar | Criar o pedido das vendas da BALLX |
| Gerenciar situações dos Pedidos | Cancelar o pedido quando a venda é cancelada |
| Lançar estoque em Pedidos de Venda | Baixar o estoque da venda (e devolver no cancelamento) |
| Integrações e Lojas Virtuais | Identificar a BALLX como canal de venda |

❌ A BALLX **não** pede permissão para excluir produtos, clientes, pedidos ou categorias.

---

## 11. Desconectar

No painel **Integração**, clique em **"Desconectar"**.

- A BALLX para de buscar produtos e de enviar pedidos.
- **Nada é apagado no seu Bling.**
- Os produtos que já estão na BALLX continuam na sua loja até você retirá-los.

Você também pode cancelar a autorização pelo próprio Bling, na área de aplicativos autorizados.

---

## 12. Perguntas frequentes

**Preciso pagar algo para integrar?**
A integração é um recurso da ballx.store para os vendedores. A conta do Bling é sua, no plano que você já usa.

**Mudei o preço no Bling e não mudou na BALLX.**
Espere a próxima sincronização (de hora em hora) ou clique em **"Sincronizar agora"**.

**Um produto não apareceu na loja.**
Veja em **Últimas atividades**. Pode estar **sem estoque**, ser de uma **marca em avaliação** ou ser de um tipo de produto que não é do esporte.

**A cor ou o tamanho não apareceu para o comprador.**
Só aparecem as opções com estoque. Confira o estoque dessa variação no Bling.

**O pedido entrou, mas o estoque não baixou.**
Veja em **Últimas atividades**. Se aparecer "erro 403", reconecte o Bling (**Desconectar → Conectar meu Bling**) para renovar as permissões.

**Posso editar o produto pela BALLX?**
Não. Produtos do Bling são editados **no Bling**, para os dois nunca ficarem diferentes.

**Vendo em outros canais também. Dá conflito de estoque?**
Não. A BALLX baixa o estoque no Bling a cada venda e lê o saldo atualizado do Bling, então todos os seus canais enxergam o mesmo estoque.

---

## 13. Suporte

- 🛒 **Painel do vendedor → Integração**, na ballx.store
- 💬 **Assistente BALLX**, no próprio site
- ✉️ **ballx.criptomoeda@gmail.com**

---

<p align="center"><b>BALLX — Onde blockchain encontra o esporte real.</b></p>
