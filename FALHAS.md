# Falhas

| data | o que quebrou | menor correção | prompt \| infra |
|---|---|---|---|
| 12/12/2026 | número com unidade longa ("+1.500 imóveis") saía cortado na direita e a marca comprida passava da margem | `palco.html`: o número encolhe até caber; espaçamento da marca em `em`, para escalar junto | infra |
