# masterset-30th-celebration
Projeto pessoal para acompanhar preços da coleção Pokémon TCG 30th Celebration


Projeto pessoal, sem fins comerciais, para acompanhar a evolução de preços das cartas da coleção Pokémon TCG: 30th Celebration (e da 30th Celebration Classic Collection) e planejar a montagem de um master set.

O que o projeto faz
Mantém um checklist da coleção (cartas principais, secretas, Classic Collection, energias e promos).
Consulta uma vez por dia o preço das cartas que ainda faltam na coleção, nas versões em inglês e em português.
Guarda a série histórica localmente e calcula tendências de preço (queda, estabilização) para indicar o melhor momento de compra.
Exibe os dados num painel privado de uso pessoal.
Fontes de dados
MYP Cards — preços via API pública do MYP Cards. Dados de preço: MYP Cards.
Uso da API
Execução local, uma vez por dia, com limite de requisições respeitado (estimativa de ~500 requisições/dia).
Endpoints: edicoes, precos, carta, produto (incluindo histórico) e categoria.
Os dados ficam apenas no computador do autor; não são publicados, redistribuídos nem revendidos.
Status
Em desenvolvimento. O código-fonte é mantido localmente.
