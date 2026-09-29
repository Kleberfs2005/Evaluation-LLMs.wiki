#teste
## Etapa 09: Processamento e Consolidação de Métricas
[⬆️ Voltar ao topo](#topo)
[Etapa_09](Etapa 09: Configurações extras)


Este script atua como um *pipeline* de integração (ETL), consolidando as métricas provenientes de três dimensões de avaliação distintas — estrutural, semântica e funcional — em uma matriz tabular padronizada e otimizada para análise estatística multivariada.

### Fluxo de Execução (*Pipeline*)

1. **Ingestão de Dados Estruturais (SonarQube)**
* Carrega métricas de análise estática de código (e.g., complexidade cognitiva, *bugs*, *code smells*).
* **Entrada:** `metricas_completas_swebench.csv`


2. **Extração de Dados Semânticos (Avaliação via LLM)**
* Realiza o *parsing* das inferências geradas, isolando as pontuações numéricas associadas às métricas heurísticas `M_profundidade`, `M_integridade` e `M_defesa`.
* **Entrada:** `metricas_estruturais_extraidas.jsonl`


3. **Mapeamento de Dados Funcionais (`pass@1`)**
* Processa o artefato de validação dos testes funcionais. Aplica codificação binária (*boolean encoding*) para o status de resolução: `1` (resolvido com sucesso) e `0` (falha).
* **Entrada:** Arquivo JSON de resultados de execução.


4. **Junção (*Merge*) e Sanitização**
* Executa um *inner join* entre os três conjuntos de dados utilizando `instance_id` como chave primária.
* Promove a limpeza da base: retém exclusivamente as *features* numéricas de interesse do projeto e descarta registros incompletos ou inconsistentes (remoção de NAs).


5. **Exportação (*Output*)**
* Realiza o *casting* final para padronização dos tipos numéricos (inteiros e pontos flutuantes) e persiste o *dataset* unificado.
* **Saída:** `matriz_consolidada.csv`

> 📄 **Script de execução:** `consolidar_valor.py` <br>
> 📄 **Artefato gerado(saída):** `matriz_consolidada.csv´


## Etapa 10 - Testes de Normalidade (Shapiro-Wilk) e Estatísticos
[⬆️ Voltar ao topo](#topo)

Este script aplica os testes estatísticos na matriz de dados consolidada. Sua função no *pipeline* é avaliar a distribuição dos dados e computar a correlação das métricas independentes (estruturais e semânticas) com a variável dependente binária que indica o sucesso funcional do *patch* (`pass@1`).

### 1. **Validação e Log de Desbalanceamento da Amostra:**
* O código calcula a proporção exata de sucesso dividindo as instâncias resolvidas pelo total avaliado (`n_resolvidas` / `n_total`).
* Como mecanismo de controle, o script emite um alerta no console (`[Nota de limitação]`) informando o desbalanceamento das classes (sucesso vs. falha). Este passo serve para balizar as parametrizações da modelagem preditiva futura, com referência direta à seção 4.6 do artigo.


### 2. **Seleção e Filtro de *Features*:**
* O script sanitiza o *dataframe* para manter apenas as variáveis de interesse para o teste estatístico.
* **Inclusões:** Isola as três métricas semânticas (`M_profundidade`, `M_integridade` e `M_defesa`) e as métricas estruturais `sqale_index` e `violations` (utilizadas tecnicamente como *proxies* no experimento).
* **Exclusões:** Remove as colunas de `code_smells` e `bugs` da estrutura de dados antes do processamento matemático.


### 3. **Execução dos Testes Matemáticos:**
* **Teste de Shapiro-Wilk:** O algoritmo aplica o teste de Shapiro para aferir a normalidade da distribuição dos dados de cada métrica selecionada.
* **Análise de Correlação e Valor-p:** O script cruza cada métrica individualmente com o identificador `pass@1`. O objetivo da rotina é calcular a correlação e extrair o valor-p (\(p-value\)) de cada variável, estruturando a base numérica que será exportada ou plotada para a análise final do experimento (identificação de \(p < 0.05\)).

> 📄 **Script de execução:** `CalcNormal-Spearma.py` <br>
> 📄 **Artefato gerado(saída):** `matriz_correlação_spearman.csv´, `matriz_p_values_spearman.csv´ e `figura hotmap.png´