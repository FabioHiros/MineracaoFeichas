# Projeto Final — Mineração de Dados com apoio de LLM via API

**Quem gasta mais (ou menos) do que deveria? Eficiência de combustível comparada com carros semelhantes**
Fábio Hiroshi · 6 DSM

Toda a análise usa unidades brasileiras: **km/l**, **kg**, **cv** e **litros** (a base original está em mpg, libras, hp e polegadas cúbicas).

**Pergunta:** quais carros gastam muito mais ou muito menos combustível do que deveriam para o seu peso, potência e época?

**Método:** para cada carro, os 5 carros mais parecidos em potência, peso e ano (distância Euclidiana em dados padronizados) definem o consumo esperado. A diferença entre o consumo real e o esperado revela os carros surpreendentemente econômicos e os de alto consumo (outliers por IQR e Z-score).

## Arquivos

| Entrega | Onde |
|---|---|
| Código | `projeto_final.ipynb` |
| Dataset | `data/auto-mpg.data` — Auto MPG, UCI ([fonte](https://archive.ics.uci.edu/dataset/9/auto+mpg), [Kaggle](https://www.kaggle.com/datasets/uciml/autompg-dataset)) |
| Resultados | tabelas e gráficos no notebook (seções 6–9); `resultados/resumo_mineracao.json` |
| Integração LLM | seção 11; `resultados/prompt_llm.txt` e `resultados/resposta_llm.md` (resposta avaliada) |
| Versão anterior do prompt | `resultados/versao1/`: respostas da primeira versão (em mpg), em que foi detectado o erro sistemático corrigido na versão atual |
| Avaliação da LLM | seção 12: checklist, conferência automática dos números e teste de consistência (`resultados/llm_testes/`) |
| Conclusão | seção 13 |

## Técnicas utilizadas

- Qualidade dos dados: ausentes, duplicidades, grafias inconsistentes, registros suspeitos
- Tratamento de ausentes: mediana de `horsepower` por número de cilindros
- Conversão para unidades brasileiras e engenharia de atributos: marca, indicadores de validação (`diesel`, `rotativo`)
- Seleção de atributos por correlação e pelo objetivo da pergunta
- Padronização Z-score
- Similaridade e distância Euclidiana: os 5 "gêmeos" de cada carro e o consumo esperado
- Outliers: IQR e Z-score nos atributos e na diferença real − esperado
- Análise com Pandas: origens (comparação bruta vs. ajustada), períodos, cilindros
- Testes de robustez: 7 cenários (k, mediana, atributos extras, sem o ano)
- LLM (Google Gemini, `gemini-3.8-flash`, via SDK `google-genai`) recebendo somente o resumo agregado

## Como executar

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env        # coloque sua GEMINI_API_KEY no .env
jupyter nbconvert --to notebook --execute --inplace projeto_final.ipynb
```

As respostas da LLM já avaliadas ficam salvas e são reutilizadas (a LLM não é determinística). Para gerar novas, use `NOVA_CHAMADA = True` na seção 11 e refaça a avaliação da seção 12. Sem chave de API, o notebook roda normalmente usando as respostas salvas. A chave **não** faz parte da entrega.
