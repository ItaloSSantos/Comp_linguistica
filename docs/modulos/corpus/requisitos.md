# Requisitos do módulo de corpus

## Requisitos funcionais iniciais

- Importar texto UTF-8 e preservar o arquivo/fonte original.
- Registrar metadados e permissões de uso.
- Pesquisar formas exatas e, futuramente, variantes normalizadas sem apagar a grafia original.
- Exibir contexto anterior e posterior (KWIC).
- Abrir a frase e o documento de origem.
- Calcular frequências e exportar resultados.
- Anotar cada ocorrência com categoria, função, observação, responsável, data e grau de certeza.

## Requisitos não funcionais

- Preservação de Unicode, diacríticos e grafias específicas.
- Rastreabilidade de transformações e anotações.
- Busca reproduzível e resultados exportáveis.
- Controle de acesso por projeto/corpus.
- Não expor dados restritos em logs, demonstrações ou ambientes públicos.

## Questões em aberto

- Quais formatos e convenções ortográficas estão presentes no material?
- Como representar variantes, segmentação e unidades morfológicas?
- Quais metadados podem ser armazenados e compartilhados?
- Como registrar divergências entre anotadores?
