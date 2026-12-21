# Maré e Pesca Nordeste

App web (instalável no Android) com tábua de marés, lua, sol, períodos solunares, vento, ondas, chuva e temperatura da água para o litoral do Nordeste, do Maranhão à Bahia.

- Marés: calculadas no aparelho a partir das constantes harmônicas do TICON-4 (CC BY 4.0) via [Neaps tide database](https://github.com/openwatersio/tide-database) e [@neaps/tide-predictor](https://github.com/openwatersio/neaps) (MIT). Funcionam sem internet.
- Tempo e mar: [Open-Meteo](https://open-meteo.com/) (uso não comercial, CC BY 4.0).
- Lua e sol: [SunCalc](https://github.com/mourner/suncalc) (BSD-2).

Não use para navegação. Confira sempre a tábua oficial da Marinha.

## Publicar

Settings → Pages → Source: "Deploy from a branch", branch `main`, pasta `/ (root)`.
