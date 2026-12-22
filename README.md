<a href="https://mikeshiryu.github.io/dashboard-suporte-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="Dashboard de Suporte. Um chat esquecido não estraga mais a média"></a>

# Dashboard de Suporte

Bastava alguém esquecer um atendimento aberto para o tempo médio do time inteiro subir. Este painel separa esses casos dos normais e mostra, por pessoa, para onde o tempo está indo.

**[Abrir a demonstração](https://mikeshiryu.github.io/dashboard-suporte-showcase/demo/)** | [Ler sobre ele no site](https://mikeshiryu.github.io/projetos/dashboard-de-suporte/)

Fiz este sistema no chatPro, onde eu trabalho. O código é da empresa e fica fechado, então aqui você encontra a demonstração, com dados inventados.

<a href="https://mikeshiryu.github.io/dashboard-suporte-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: Dashboard de Suporte, com dados fictícios"></a>

## O caminho de um número

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-dashboard-de-suporte-celular.svg">
    <img src="./assets/readme/fluxo-dashboard-de-suporte.svg" width="100%" alt="Caminho do dado em Dashboard de Suporte. 1, Planilha: os atendimentos do período. 2, Limpeza: tira o repetido, acerta as horas. 3, Conta dupla: Python, navegador. 4, Corte: casos normais, casos críticos. 5, Painel: nove indicadores por pessoa.">
  </picture>
</p>

## De onde veio cada escolha

Dividi o tempo em dois porque cada um pede uma atitude. Se o tempo normal sobe, vale conversar com o time todo. Se aparece um crítico, é um caso para olhar de perto.

O corte entre eles vem da estatística, pelo intervalo entre quartis. Eu poderia ter escolhido um número de horas no olho, só que ele ficaria velho assim que o ritmo do time mudasse.

As contas são feitas em Python e o navegador refaz para conferir. Se der diferença, o painel mostra onde.

Quando alguém importa a planilha, ela vale para todo mundo. Assim a reunião começa com todos olhando o mesmo número.

Os alertas seguem regras fixas. Dava para pedir que uma IA escrevesse, mas aí a liderança não conseguiria refazer a conta.

## Um pedaço do código

Aqui está o corte na prática. Ele marca cada atendimento como normal ou crítico e depois junta por pessoa.

```python
import pandas as pd

def por_pessoa(df: pd.DataFrame) -> pd.DataFrame:
    q1, q3 = df["minutos"].quantile([0.25, 0.75])
    corte = q3 + 1.5 * (q3 - q1)
    df = df.assign(caso=(df["minutos"] > corte).map({True: "crítico", False: "normal"}))
    return df.pivot_table(index="pessoa", columns="caso", values="minutos", aggfunc=["count", "mean"])
```

Escrevi este exemplo só para o README, já que o código do sistema é fechado.

## Com o que foi feito

| Peça | Onde entra |
|---|---|
| Python, pandas e FastAPI | Leitura da planilha, indicadores e análise |
| React, TypeScript e Recharts | Painel, filtros e gráficos |
| Supabase e PostgreSQL | Acesso por papel e a importação que vale para todos |
| Vitest | Testes da separação dos tempos |

<details>
<summary><b>Ver as telas</b></summary>
<br>

| <img src="./assets/readme/tela-operacional.png" width="100%" alt="Quanto o time atendeu e por qual motivo"> | <img src="./assets/readme/tela-executiva.png" width="100%" alt="Os nove indicadores de uma vez"> |
|---|---|
| Quanto o time atendeu e por qual motivo | Os nove indicadores de uma vez |

| <img src="./assets/readme/tela-insights.png" width="100%" alt="O que vai bem e o que precisa de atenção"> | <img src="./assets/readme/tela-avancada.png" width="100%" alt="Os casos fora da curva, por pessoa"> |
|---|---|
| O que vai bem e o que precisa de atenção | Os casos fora da curva, por pessoa |

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
