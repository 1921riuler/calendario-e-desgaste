# Calendário e desgaste

Mostra quantos jogos cada clube da Série A fez de 2019 a 2026, com quanto descanso e quantos quilômetros de viagem. Também mede se o cansaço aparece no resultado e o efeito da altitude nas copas sul-americanas.

Página: https://1921riuler.github.io/calendario-e-desgaste/

- **Método:** [base-futebol-br/analises/calendario](https://github.com/1921riuler/base-futebol-br/tree/main/analises/calendario).
- **Dados:** API-Football. Só métricas derivadas são publicadas.

## Como atualizar

1. Rode `python coleta/coletar_calendario.py` no fut_data.
2. Rode `python analises/calendario/analise.py ../calendario-e-desgaste/dados.json` na base.
3. Faça o commit do `dados.json`.
