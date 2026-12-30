# O que vai mudar nos preços em 2027

Simulador interativo desenvolvido para a **Renascença**, que permite estimar o impacto de alguns aumentos e atualizações de preços previstos para 2027 no orçamento mensal das famílias.

O utilizador responde a um conjunto de perguntas sobre as suas despesas e recebe uma estimativa do aumento mensal e anual, acompanhada de uma discriminação por categoria.

## Funcionalidades

O simulador está organizado em seis etapas:

1. **Eletricidade** — permite selecionar o fornecedor e indicar a despesa mensal atual.
2. **Gás natural** — permite selecionar o fornecedor e indicar a despesa mensal atual.
3. **Telecomunicações** — considera o operador, o tipo de serviço e as condições de atualização aplicáveis.
4. **Habitação** — estima a atualização da renda quando aplicável. Inclui uma nota informativa sobre o crédito à habitação, mas não calcula eventuais alterações da prestação associadas à Euribor.
5. **Transportes** — permite selecionar mais do que um meio de transporte e introduzir a despesa correspondente.
6. **Água e resíduos** — contempla as atualizações consideradas para Lisboa e Porto.

No final, são apresentados:
- o aumento mensal estimado;
- o aumento anual estimado, considerando a manutenção dos valores durante 12 meses;
- a despesa mensal atual e a despesa mensal estimada;
- uma discriminação dos aumentos por categoria;
- um gráfico que compara o impacto das diferentes despesas.

## Tecnologias

- **HTML** — estrutura e conteúdo;
- **CSS** — apresentação visual e adaptação a diferentes dimensões de ecrã;
- **JavaScript** — navegação entre etapas, recolha das respostas e cálculos.

O projeto utiliza também as fontes Figtree e Zalando Sans, disponibilizadas através do Google Fonts.

## Como executar

O simulador é uma página estática e não necessita de instalação de dependências ou de um servidor de aplicação.

Para o executar localmente:

1. Descarregar ou clonar este repositório.
2. Abrir o ficheiro `index.html` num navegador atualizado.

## Publicação

O projeto pode ser publicado através do **GitHub Pages**:

1. Colocar o ficheiro `index.html` na localização definida para publicação.
2. Nas definições do repositório, ativar o GitHub Pages e selecionar a branch e a pasta pretendidas.
3. Aceder ao endereço disponibilizado pelo GitHub Pages.

Depois de cada atualização do ficheiro, o GitHub Pages publica a nova versão de acordo com a configuração do repositório.

## Metodologia e limitações

Os cálculos têm por base aumentos e previsões considerados para 2027. São aplicadas as taxas ou os acréscimos conhecidos para cada operador ou categoria.

Alguns valores são estimativas e não garantem que o aumento individual corresponda ao resultado apresentado. Em particular:

- As referências de 3% utilizadas em alguns serviços de telecomunicações são estimativas; a atualização efetiva depende do operador, do serviço e do contrato.
- As taxas médias dos transportes não representam necessariamente o aumento de cada percurso ou título.
- No Porto, a estimativa de 3,4% é aplicada à fatura indicada pelo utilizador, embora a atualização incida nas tarifas de água e saneamento.
- A atualização da renda depende das condições legais aplicáveis e da comunicação do senhorio.
- O crédito à habitação não entra nos cálculos, uma vez que a evolução da prestação depende das condições de cada contrato e da evolução da Euribor.

Os resultados devem, por isso, ser interpretados como uma **simulação indicativa**, e não como uma previsão individual garantida.

## Privacidade

As respostas e os resultados são processados no próprio navegador. O simulador não implementa mecanismos próprios para enviar os valores introduzidos pelo utilizador para um servidor ou para os guardar numa base de dados.

A página carrega as fontes tipográficas através do Google Fonts, pelo que o navegador pode estabelecer ligações aos servidores desse serviço para obter as fontes.

## Desenvolvimento

O simulador foi desenvolvido com recurso a ferramentas de inteligência artificial, sobretudo Claude, com orientação, revisão e validação editorial humana.

---

**Renascença** — Simulador sobre a evolução dos preços em 2027.
