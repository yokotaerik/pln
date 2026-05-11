# PC 7 — Comparação de Tokenizadores de Sentença
### NLTK Punkt · spaCy — aplicados a *Dom Casmurro*

**Corpus:** Dom Casmurro — Machado de Assis (Project Gutenberg #55752)
**Disciplina:** Processamento de Linguagem Natural (PLN)

---

## 1. Objetivo

Avaliar e comparar **quatro modelos de tokenizadores de sentença** disponíveis em bibliotecas como NLTK e spaCy, medindo:

- Quantidade de sentenças geradas
- Comprimento médio das sentenças (em palavras e caracteres)
- Velocidade de processamento (tempo em ms)
- Qualidade qualitativa: casos problemáticos e divergências entre os modelos

> **Por que tokenização de sentença importa?**
> É um passo inicial em pipelines de PLN. Erros aqui se propagam para análise de sentimento, tradução, sumarização e outros *downstream tasks*.

---

## 2. Corpus — Dom Casmurro

- Romance de **1899** de Machado de Assis
- Narrador em 1ª pessoa, português literário do século XIX
- Texto obtido via HTTP direto do Project Gutenberg (edição #55752)
- Pré-processamento: remoção do cabeçalho/rodapé via marcadores `*** START ***` / `*** END ***` e normalização de quebras de linha
- **380.927 caracteres** de texto corrido após limpeza
- Desafios típicos: diálogos com travessão, reticências, numeração romana de capítulos, abreviações de época (`Sr.`, `Dr.`, `cap.`) e grafia pré-acordo (`philosophia`, `extranhos`, `cousa`)

---

## 3. Os 4 Tokenizadores Avaliados

| # | Tokenizador | Biblioteca | Estratégia |
|---|-------------|------------|------------|
| 1 | NLTK Punkt Pré-treinado (PT) | NLTK | Estatístico não-supervisionado (corpus genérico PT) |
| 2 | NLTK Punkt Treinado na Obra  | NLTK | Estatístico não-supervisionado (corpus = Dom Casmurro) |
| 3 | spaCy `pt_core_news_sm`      | spaCy | Parser de dependência sintática (modelo neural pequeno) |
| 4 | spaCy `pt_core_news_md`      | spaCy | Parser de dependência sintática (modelo neural médio) |

---

## 4. Como Funciona o Punkt (NLTK)

Algoritmo **não-supervisionado**. Aprende automaticamente a partir do corpus:

- Quais tokens são abreviações (`Sr.`, `Dr.`, `cap.`)
- Quais pontos finais marcam fim de sentença
- *Collocations* que não devem ser separadas

**Versão pré-treinada:** aprende com corpus genérico em PT distribuído pelo NLTK
**Versão treinada na obra:** aprende exclusivamente com Dom Casmurro — capta vocabulário e abreviações do Machado

**Abreviações reais aprendidas pelo Punkt na obra:**
```
['amarello', 'cap', 'd', 'etc', 'h', 's', 'sr', '«d']
```
> Observação interessante: aparecem itens como `amarello` e `«d`, indicando ruído do treino em corpus pequeno (siglas e palavras seguidas de ponto em contextos atípicos foram aprendidas como abreviações). Em corpora maiores essa lista seria mais limpa.

---

## 5. Como Funciona o spaCy

- Analisa a **estrutura sintática** da frase via parser de dependências
- Detecta fronteiras de sentença por relações gramaticais, não apenas pontuação
- Mais robusto em casos ambíguos (diálogos, reticências, travessão)
- Custo: **~9.800 ms** (modelo neural de linguagem)
- `sm` = pacote pequeno, sem vetores de palavras estáticos
- `md` = inclui vetores de palavras (50k chaves, 20k vetores)

> spaCy gera mais sentenças porque segmenta mais finamente diálogos e frases curtas

---

## 6. Resultados Comparativos

| Tokenizador | Nº Sentenças | Média Chars/Sent | Média Pal/Sent | Tempo (ms) |
|---|---|---|---|---|
| NLTK Punkt Pré-treinado (PT) | 4.134 | 100,7 | 15,9 | **87,1** |
| NLTK Punkt Treinado na Obra  | 4.119 | 101,0 | 16,0 | 266,0 |
| spaCy pt_core_news_sm        | **4.782** | 84,6 | 13,8 | 9.848,3 |
| spaCy pt_core_news_md        | 4.616 |  87,5 | 14,2 | 9.814,9 |

> spaCy detecta mais sentenças → segmenta mais finamente. Punkt produz sentenças mais longas, possivelmente unindo trechos que o spaCy separaria.

---

## 7. Visualizações

**Gráfico 1:** `pc7_comparacao_tokenizadores.png`
- Nº de sentenças · Tempo de execução · Média de palavras/sentença

**Gráfico 2:** `pc7_distribuicao.png`
- Boxplot sem outliers — curvas praticamente sobrepostas indicam resultados similares em distribuição

---

## 8. Casos Problemáticos

### Mesmo trecho, segmentações diferentes (sentenças 50–55)

**Punkt pré-treinado** começa o trecho com:
> [50] *"Ora, como tudo cança, esta monotonia acabou por exhaurir-me tambem."*

**spaCy sm**, no mesmo deslocamento, está em outra parte do texto:
> [50] *"Em tudo, se o rosto é egual, a physionomia é differente."*

Isso mostra que, ao chegar na posição 50, o **spaCy já segmentou mais** que o Punkt — coerente com a contagem total (4.782 vs. 4.134).

### Punkt produz sentenças muito longas

Em alguns trechos com ponto e vírgula ou travessão, o Punkt mantém junto o que o spaCy separa. Exemplo (sentença [54] do Punkt pré-treinado):
> *"Foi então que os bustos pintados nas paredes entraram a falar-me e a dizer-me que, uma vez que elles não alcançavam reco..."*

### spaCy quebra frases curtas separadas por `;`

Trecho do spaCy md:
> [54] *"Entretanto, vida differente não quer dizer vida peor;"*
> [55] *"é outra cousa."*

O Punkt manteria essas duas como uma única sentença.

---

## 9. Discussão

| Tokenizador | Pontos Fortes | Pontos Fracos |
|---|---|---|
| **Punkt Pré-treinado** | Rápido (87 ms), sem necessidade de treino | Abreviações específicas da obra podem falhar |
| **Punkt na Obra** | Aprende vocabulário e abreviações do Machado | Custo de treino (266 ms); aprende ruído em corpus pequeno |
| **spaCy sm** | Robusto em diálogos e frases curtas | Alto custo computacional (~10 s) |
| **spaCy md** | Vetores de palavras enriquecem outras tarefas downstream | Alto custo; pouco ganho sobre o `sm` só para segmentação |

---

## 10. Conclusão

- Todos os tokenizadores produziram resultados na **mesma ordem de grandeza** (~4.100–4.800 sentenças) e comprimento médio (~14–16 palavras)
- As diferenças aparecem nos **casos-limite**: abreviações, diálogos com travessão e frases ligadas por ponto e vírgula
- O spaCy gera ~16% mais sentenças que o Punkt — efeito direto de segmentar onde o Punkt mantém junto
- Para uso em escala em textos literários em PT, **Punkt pré-treinado** entrega o melhor equilíbrio entre velocidade e qualidade (~100× mais rápido que spaCy)
- **spaCy** vale quando se precisa do parser sintático ou de vetores no mesmo pipeline

    ### Cenários
    1-  Cenário A — você só quer segmentar sentenças:

    - Usar Punkt: paga ~90 ms ✓
    Usar spaCy: paga ~10.000 ms ✗ (101 vezes mais caro só pra segmentar)

    2 Cenário B — você precisa de NER + POS + dependências + segmentação:

    - Usar Punkt + outra coisa para NER + outra para POS + outra para dependências = muita complexidade e provavelmente ainda mais lento
    - Usar spaCy: paga os mesmos ~10.000 ms e ganha tudo de uma vez, incluindo as sentenças
