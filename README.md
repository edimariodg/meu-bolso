# Meu Bolso — Controle financeiro pessoal

App para celular (PWA) para controlar **tudo o que entra e tudo o que sai** no mês — do pãozinho ao consórcio.

## O que o app faz
- **Entradas**: salário, freelancer, venda de produtos, comissões, aluguel, rendimentos, reembolsos.
- **Despesas** em 21 categorias (mercado, padaria, água, luz, internet, combustível, saúde, consórcios, empréstimos…), com forma de pagamento (Pix, dinheiro, débito, crédito, boleto).
- **Cartão de crédito**: à vista entra na data da compra; **parcelado** recebe o valor total, a data e o número de parcelas e distribui cada parcela no mês dela (você escolhe se a 1ª cai no mês da compra ou no seguinte).
- **Fixas**: salário, contas e consórcios cadastrados uma vez entram sozinhos todo mês como *a pagar / a receber*. Consórcios mostram a parcela atual, quantas faltam e o valor que resta.
- **Histórico completo**: navegue mês a mês ou escolha períodos (mês passado, 3 ou 6 meses, ano, personalizado). Filtros por tipo, categoria, forma de pagamento, situação e busca por palavra.
- **Resumo**: quanto sobrou, comparação com o mês anterior, renda média, pior mês, % da renda comprometida com fixas, parcelas futuras do cartão, gráfico de 6 meses e reserva de emergência.
- **Backup e planilha**: backup em arquivo, restauração e exportação CSV (Excel / Google Planilhas).

> Os dados ficam **somente no aparelho**. Cada celular onde o app é instalado tem seus próprios dados.
> Faça backup com frequência (o app lembra a cada 15 dias). Para **trocar de celular**: Mais → Salvar backup no antigo e Mais → Restaurar backup no novo.

## Publicar no GitHub Pages
1. Crie um repositório público (ex.: `meu-bolso`).
2. **Add file → Upload files** e arraste todo o conteúdo desta pasta (incluindo a pasta `icons`). **Commit changes**.
3. **Settings → Pages** → branch `main`, pasta `/ (root)` → **Save**.
4. Endereço: `https://SEU-USUARIO.github.io/meu-bolso/`

## Instalar no celular
- **Android (Chrome)**: menu ⋮ → **Instalar app**.
- **iPhone (Safari)**: Compartilhar → **Adicionar à Tela de Início**.

## Atualizar
Envie os arquivos novos e aumente a versão em `sw.js` (`meubolso-v1` → `meubolso-v2`). Os dados lançados não são afetados.
