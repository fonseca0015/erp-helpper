# base_de_conhecimento_db — arquivos binários

Os arquivos binários do ChromaDB (`chroma.sqlite3` e `data_level0.bin`, ~13 MB)
NÃO foram incluídos neste push, porque o conector do GitHub só envia arquivos
de texto (UTF-8).

Opções:
1. Subir esses 2 arquivos pela interface web do GitHub (upload direto) para
   `base_de_conhecimento_db/` — aí a EC2 já sobe com os 534 chunks sem precisar
   gerar embeddings na primeira inicialização.
2. Deixar a EC2 gerar a base na primeira inicialização a partir de
   `knowledge_base.json` (precisa da OPENAI_API_KEY no .env e leva alguns minutos).

Sem esses arquivos, o /health pode subir com 0 chunks até a base ser gerada.
