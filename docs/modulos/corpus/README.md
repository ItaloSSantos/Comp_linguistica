# Módulo de análise de corpus

## Propósito

Apoiar a exploração de corpus Kaingang, permitindo localizar ocorrências de palavras, comparar contextos e registrar análises linguísticas de forma rastreável.

## Funcionalidades planejadas

1. Importação de textos e frases com identificação da fonte.
2. Busca por forma lexical, com suporte a Unicode e diacríticos.
3. Concordância KWIC (palavra-chave em contexto), com expansão para frase e documento.
4. Frequência por forma, documento e subconjunto do corpus.
5. Coocorrências, n-gramas e padrões posicionais exploratórios.
6. Anotação humana por ocorrência, incluindo múltiplas análises e estado de incerteza.
7. Exportação de resultados e trilha de auditoria.

## Princípio de modelagem

Uma palavra pode apresentar comportamentos diferentes conforme o contexto. Portanto, a classificação não deve ser fixada apenas no verbete: anotações gramaticais pertencem à **ocorrência contextual**, ligadas à forma lexical e à fonte.

## MVP recomendado

Importação → busca → KWIC → abertura do contexto completo → anotação manual → exportação. Modelos estatísticos ou IA podem ser avaliados posteriormente como apoio, sempre com validação humana.
