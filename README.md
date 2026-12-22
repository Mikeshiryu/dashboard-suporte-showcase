<a href="https://mikeshiryu.github.io/dashboard-suporte-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="Dashboard de Suporte. A média do suporte parou de enganar"></a>

# Dashboard de Suporte

O painel lê a planilha de atendimentos, separa os casos normais dos críticos e mostra, por pessoa, para onde o tempo está indo.

**[Abrir a demonstração](https://mikeshiryu.github.io/dashboard-suporte-showcase/demo/)** | [A história no site](https://mikeshiryu.github.io/projetos/dashboard-de-suporte/)

Sistema do chatPro, onde trabalho. O código é da empresa e fica fechado. A demonstração usa dados fictícios.

<a href="https://mikeshiryu.github.io/dashboard-suporte-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: Dashboard de Suporte, com dados fictícios"></a>

## O caminho de um número

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-dashboard-de-suporte-celular.svg">
    <img src="./assets/readme/fluxo-dashboard-de-suporte.svg" width="100%" alt="Caminho do dado em Dashboard de Suporte. 1, Planilha: os atendimentos do período. 2, Limpeza: tira o repetido, acerta as horas. 3, Conta dupla: Python, navegador. 4, Corte: casos normais, casos críticos. 5, Painel: nove indicadores por pessoa.">
  </picture>
</p>

## Decisões técnicas

| Escolhi | Em vez de | Porque |
|---|---|---|
| Dois tempos, o normal e o crítico | Uma média só | Cada número pede uma ação diferente da liderança |
| Corte estatístico pelo intervalo entre quartis | Um limite fixo em horas | O corte acompanha o ritmo do próprio time |
| Python como fonte da verdade e o navegador conferindo | Uma conta só | Se as duas divergem, o painel mostra onde |
| Uma importação ativa para todos | Cada navegador com a sua | A reunião começa com todo mundo vendo o mesmo número |
| Alertas por regra fixa | Texto gerado por IA | A liderança consegue refazer a conta |

## Um pedaço por dentro

O corte separa o que é rotina do que merece uma conversa.

```python
import pandas as pd

def por_pessoa(df: pd.DataFrame) -> pd.DataFrame:
    q1, q3 = df["minutos"].quantile([0.25, 0.75])
    corte = q3 + 1.5 * (q3 - q1)
    df = df.assign(caso=(df["minutos"] > corte).map({True: "crítico", False: "normal"}))
    return df.pivot_table(index="pessoa", columns="caso", values="minutos", aggfunc=["count", "mean"])
```

Exemplo escrito para este README. O código do sistema é fechado.

## Do que é feito

| Peça | Onde entra |
|---|---|
| Python, pandas e FastAPI | Leitura da planilha, indicadores e análise |
| React, TypeScript e Recharts | Painel, filtros e gráficos |
| Supabase e PostgreSQL | Acesso por papel e a importação que vale para todos |
| Vitest | Testes da separação dos tempos |

<details>
<summary><b>Ver as telas</b></summary>
<br>

| <img src="./assets/readme/tela-operacional.png" width="100%" alt="Volume, evolução e motivos de atendimento"> | <img src="./assets/readme/tela-executiva.png" width="100%" alt="Os nove indicadores da operação"> |
|---|---|
| Volume, evolução e motivos de atendimento | Os nove indicadores da operação |

| <img src="./assets/readme/tela-insights.png" width="100%" alt="Pontos fortes, gargalos e riscos na mesma tela"> | <img src="./assets/readme/tela-avancada.png" width="100%" alt="Os casos fora da curva, por pessoa"> |
|---|---|
| Pontos fortes, gargalos e riscos na mesma tela | Os casos fora da curva, por pessoa |

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
