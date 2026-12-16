# ADR-001: Busca Léxica (BM25) + Recuperação Híbrida em Documentos Técnicos, Fiscais e Jurídicos

* **Status:** Aceito e em produção
* **Autor:** Nícolas Paulo Nasário
* **Contexto:** Pipelines de classificação e recuperação de documentos regulatórios (legislação tributária, processos judiciais e bases técnicas) com alta exigência de precisão e controle de custos de inferência.

---

## 1. Contexto e Problema

Soluções padrão de RAG costumam depender exclusivamente de **busca vetorial densa** (*embeddings* + distância de cosseno) combinada a chamadas diretas de LLMs para classificar ou extrair evidências de documentos longos.

Em domínios técnicos de alta precisão (códigos de assunto processual, artigos de lei como `LCP 214/2025`, siglas fiscais como `ICMS/PIS/COFINS`, números de benefícios ou termos exatos), o uso isolado de busca vetorial e LLMs apresenta três falhas críticas em produção:

1. **Perda de precisão em termos exatos:** *embeddings* aproximam significados semanticamente parecidos, mas falham com frequência em códigos numéricos, siglas curtas e termos normativos exatos (gerando falsos positivos custosos).
2. **Custo desproporcional por volume:** enviar milhares de documentos ou páginas inteiras para geração de *embeddings* e classificação via LLM escala mal financeiramente em rotinas recorrentes ou em lote.
3. **Latência e não-determinismo:** depender exclusivamente do LLM para triagem inicial aumenta a latência P95 e introduz variabilidade em regras que deveriam ser previsíveis.

---

## 2. Decisão Arquitetural

Adotar **BM25 (Okapi BM25)** como primeira camada determinística de recuperação e triagem — operando isoladamente quando a correspondência normativa é exata, ou em **arquitetura híbrida (BM25 + Busca Vetorial com *Reciprocal Rank Fusion — RRF*)** quando há necessidade de capturar sinônimos e contexto semântico:

```text
Consulta / Documento
   ├── Camada 1 (Determinística · Baixo Custo): BM25 + Normalização Léxica
   │      ├── Match de alta confiança -> Classificação direta (custo de token = 0)
   │      └── Zona cinzenta / Sinônimos -> Segue para Camada 2
   └── Camada 2 (Cognitiva · Sob Demanda): Busca Vetorial (pgvector) + Fusão RRF + LLM com Guardrails (Pydantic)
```

---

## 3. Alternativas Consideradas

| Abordagem | Prós | Por que foi descartada como solução única |
| :--- | :--- | :--- |
| **Busca Vetorial Pura (`pgvector` / `Pinecone`)** | Excelente para paráfrases e perguntas abertas em linguagem natural. | Erra códigos exatos/siglas técnicas e exige custo contínuo de *embedding* + reindexação para bases que mudam frequentemente. |
| **Consultas SQL `LIKE` / `ILIKE` ou Regex puro** | Zero custo externo e 100% determinístico. | Não oferece ranqueamento por relevância (*TF-IDF* / saturação de frequência / normalização por tamanho do documento) e quebra com pequenas variações textuais. |
| **Classificação direta via LLM em 100% dos documentos** | Alta flexibilidade inicial na fase de protótipo. | Custo alto em escala, latência elevada e risco de alucinação em documentos extensos sem filtro prévio. |

---

## 4. Consequências e Trade-offs Medidos

### Ganhos obtidos
* **Redução drástica de custo de API:** grande parte do volume passa a ser resolvida localmente em memória pela camada BM25/determinística, acionando o LLM apenas nos casos realmente ambíguos.
* **Alta acurácia em termos normativos:** eliminação de confusão entre códigos e institutos jurídicos/tributários parecidos semanticamente, mas distintos na regra de negócio.
* **Latência em milissegundos:** a etapa léxica roda em CPU comum sem dependência de rede ou *rate limits* de provedores externos.

### Trade-offs assumidos
* **Sinônimos puros não são capturados só por BM25:** exige manutenção de normalização textual (acentos, stem/variações) e acionamento da camada vetorial híbrida para perguntas abertas de usuários finais.
* **Duas camadas de calibração:** em modo híbrido (BM25 + vetorial), é necessário calibrar o peso da fusão (*RRF*) e monitorar regressões de recuperação com conjunto fixo de casos de teste (*golden dataset*).

---

## 5. Lição de Engenharia

> **Núcleo determinístico, borda cognitiva:** antes de jogar um problema inteiro para um LLM caro, isole o que pode ser resolvido de forma matemática, barata e auditável (como BM25 + validação de schema) e reserve o modelo de linguagem para onde raciocínio semântico realmente gera retorno.
