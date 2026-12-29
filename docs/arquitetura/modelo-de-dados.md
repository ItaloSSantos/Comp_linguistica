# Modelo de dados — primeira proposta

## Corpus

- **Documento:** identificador, título, fonte, autoria conforme autorização, data, licença/permissão, variante e metadados.
- **Segmento:** frase ou unidade textual, posição no documento e grafia original.
- **Token/ocorrência:** forma observada, posição, contexto e ligação ao segmento.
- **Forma lexical:** forma de referência opcional, sem substituir a forma original.
- **Anotação:** ocorrência, esquema/categoria, valor, responsável, data, justificativa, versão e grau de certeza.

## Experimento

- **Sessão:** participante pseudonimizado, protocolo, equipamento e condições.
- **Estímulo:** texto/frase apresentada, versão, ordem e parâmetros de exibição.
- **AOI:** região de interesse associada a palavra, segmento ou área da tela.
- **Amostra ocular:** timestamp, coordenadas, confiança e metadados de aquisição.
- **Evento:** fixação/sacada ou outro evento derivado, com algoritmo e parâmetros registrados.

## Requisito de integração

IDs estáveis devem ligar estímulos e AOIs às unidades linguísticas do corpus. Dados pessoais e chaves de identificação dos participantes devem ficar separados dos dados de análise sempre que possível.
