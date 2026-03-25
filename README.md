# Relatório — Paralelização do Avaliador de Arquivos de Log

**Disciplina:** Programação Paralela e Distribuída
**Aluno(s):** _(preencher)_
**Turma:** _(preencher)_
**Professor:** _(preencher)_
**Data:** 25/03/2026

---

## 1. Descrição do Problema

O programa resolve o problema de **processamento de grandes volumes de arquivos de log operacionais**. Cada arquivo de texto contém registros com palavras-chave (`erro`, `warning`, `info`) misturadas a outras palavras, e o sistema deve consolidar estatísticas globais de linhas, palavras, caracteres e ocorrências de cada palavra-chave.

**Objetivo do programa:** processar 1.000 arquivos de log e gerar um relatório consolidado com totais de linhas, palavras, caracteres e contagem de palavras-chave.

**Volume de dados processado:**
- 1.000 arquivos `.txt`
- 10.000.000 de linhas no total
- 200.000.000 de palavras
- 1.366.663.305 caracteres

**Algoritmo utilizado:** varredura linear de cada arquivo linha a linha, com acumulação de contadores. A paralelização é feita via `multiprocessing.Pool`, distribuindo os arquivos entre os processos com `pool.map`.

**Complexidade aproximada:** O(N × L), onde N é o número de arquivos e L é o número médio de linhas por arquivo — complexidade linear no tamanho total da entrada.

**Objetivo da paralelização:** reduzir o tempo de execução dividindo os arquivos entre múltiplos processos que trabalham simultaneamente, aproveitando os núcleos disponíveis da CPU.

---

## 2. Ambiente Experimental

| Item | Descrição |
|---|---|
| Processador | Intel / AMD (verificar na máquina) |
| Número de núcleos | _(preencher — ex: 8 núcleos físicos)_ |
| Memória RAM | _(preencher — ex: 16 GB)_ |
| Sistema Operacional | Windows 10/11 |
| Linguagem utilizada | Python 3 |
| Biblioteca de paralelização | `multiprocessing` (módulo padrão do Python) |
| Versão do Python | Python 3.x |

---

## 3. Metodologia de Testes

**Medição do tempo:** o tempo de execução foi medido com `time.time()` do Python, capturando o instante antes e depois do processamento completo (incluindo consolidação dos resultados).

**Configurações testadas:**
- 1 processo (versão serial)
- 2 processos
- 4 processos
- 8 processos
- 12 processos

**Número de execuções:** 1 execução por configuração, executadas em sequência no mesmo script, na mesma sessão, garantindo condições similares de cache e carga do sistema.

**Entrada utilizada:** pasta `log2` com 1.000 arquivos `.txt`, cada um com 10.000 linhas e 20 palavras por linha.

**Condições de execução:** máquina pessoal com carga normal do sistema operacional, sem isolamento de processos externos.

---

## 4. Resultados Experimentais

| Nº Processos | Tempo de Execução (s) |
|---|---|
| 1 (serial) | 37,5174 |
| 2 | 25,7832 |
| 4 | 13,8943 |
| 8 | 9,1216 |
| 12 | 10,0119 |

---

## 5. Cálculo de Speedup e Eficiência

**Fórmulas utilizadas:**

```
Speedup(p) = T(1) / T(p)

Eficiência(p) = Speedup(p) / p
```

Onde:
- `T(1)` = tempo da execução serial = **37,5174 s**
- `T(p)` = tempo com p processos
- `p` = número de processos

---

## 6. Tabela de Resultados

| Processos | Tempo (s) | Speedup | Eficiência |
|---|---|---|---|
| 1 | 37,5174 | 1,0000 | 1,0000 |
| 2 | 25,7832 | 1,4551 | 0,7276 |
| 4 | 13,8943 | 2,7002 | 0,6751 |
| 8 | 9,1216 | 4,1130 | 0,5141 |
| 12 | 10,0119 | 3,7473 | 0,3123 |

---

## 7. Gráfico de Tempo de Execução

```
Tempo (s)
  40 |*
  35 |
  30 |
  25 |  *
  20 |
  15 |
  10 |     *   *  *
   5 |
   0 +------------------
      1   2   4   8  12
         Nº de Processos
```

> O tempo cai expressivamente de 1 para 8 processos, e sobe levemente em 12, indicando saturação.

---

## 8. Gráfico de Speedup

```
Speedup
  12 |              (ideal)
  10 |          /
   8 |        /
   6 |      /
   4 |    /       * (8p)
   2 |  /    *       * (12p)
   1 |* (1p)
   0 +---------------------
      1   2   4   8   12
          Nº de Processos

  * = speedup real    / = speedup ideal (linear)
```

---

## 9. Gráfico de Eficiência

```
Eficiência
  1,00 |* (1p)
  0,75 |  * (2p)
  0,50 |     * (4p)  * (8p)
  0,25 |                 * (12p)
  0,00 +------------------------
        1   2   4   8   12
            Nº de Processos
```

> A eficiência declina continuamente com o aumento de processos, o que é esperado pelo overhead de paralelização.

---

## 10. Análise dos Resultados

**O speedup obtido foi próximo do ideal?**
Não. O speedup ideal com 8 processos seria 8,0x, mas o obtido foi **4,11x** — aproximadamente metade do ideal. Isso indica que nem todo o processamento é paralelizável, conforme previsto pela Lei de Amdahl.

**A aplicação apresentou escalabilidade?**
Parcialmente. O desempenho melhorou de 1 a 8 processos, mas com 12 processos o tempo piorou (de 9,12s para 10,01s), indicando que a aplicação **não escala bem além de 8 processos** neste ambiente.

**Em qual ponto a eficiência começou a cair?**
A eficiência já inicia em queda desde 2 processos (72,76%), continuando em 4p (67,51%), 8p (51,41%) e 12p (31,23%). O ponto de melhor custo-benefício foi com **4 processos**, que entrega um speedup de 2,7x com eficiência de 67,5%.

**O número de processos ultrapassa os núcleos físicos?**
Com 12 processos, é provável que o número de processos supere os núcleos físicos disponíveis, causando **contenção de CPU** e context switching excessivo — o que explica o tempo maior com 12p do que com 8p.

**Houve overhead de paralelização?**
Sim. O overhead vem de três fontes principais:
- **Criação dos processos** (`multiprocessing.Pool` faz fork do interpretador Python)
- **Distribuição das tarefas** (`pool.map` serializa e distribui a lista de arquivos)
- **Coleta dos resultados** (cada processo retorna um dicionário que é desserializado no processo principal)

**Gargalos identificados:**
- O processamento é **I/O-bound** (leitura de disco), e múltiplos processos competem pelo mesmo disco, limitando o ganho com muitos processos
- A fase de consolidação dos resultados é **serial** e representa uma fração do tempo total
- Em Python, o `multiprocessing` tem overhead maior que threads nativas de C/C++ por precisar serializar dados via pickle

---

## 11. Conclusão

O experimento demonstrou que a paralelização do avaliador de logs com `multiprocessing.Pool` trouxe **ganho real de desempenho**, reduzindo o tempo de 37,5s (serial) para 9,1s com 8 processos — uma redução de aproximadamente **75% no tempo de execução**.

O **melhor resultado absoluto** foi obtido com **8 processos** (speedup 4,11x). Com 12 processos o desempenho piorou, indicando que o overhead de criação e gerenciamento de processos supera o ganho computacional quando o número de processos ultrapassa os núcleos físicos disponíveis.

O programa **escala razoavelmente bem** até 8 processos, mas com eficiência decrescente — o que é comportamento esperado para aplicações com componente de I/O e fase serial de consolidação.

**Melhorias possíveis:**
- Usar `concurrent.futures.ProcessPoolExecutor` com `chunksize` ajustado para reduzir overhead de comunicação
- Processar os arquivos em lotes (`chunks`) ao invés de um por um, reduzindo o número de mensagens entre processos
- Adotar leitura assíncrona de I/O (`asyncio`) para workloads fortemente limitados por disco
- Em Python 3.13+, o novo modo sem GIL (`no-GIL`) poderia permitir uso de threads com desempenho real
