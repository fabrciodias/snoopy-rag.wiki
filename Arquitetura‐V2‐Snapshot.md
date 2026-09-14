# Snoopy-RAG (LPP-Acervo) — Snapshot da Arquitetura V2

O Snoopy-RAG V2 atua como o motor de recuperação do LPP-Acervo, operando com backend em Node.js, workers em Python, Supabase para persistência vetorial e embeddings do Gemini. Este documento registra o estado atual do sistema (V2) e formaliza as limitações estruturais e epistemológicas que motivaram a engenharia da V3.

## 1. Fluxo de Processamento Atual (V2)

A arquitetura atual é baseada em um modelo linear e destrutivo, tratando a extração textual como a base principal do processamento posterior. A cadeia operacional ocorre da seguinte forma:

* **Ingestão:** O documento (PDF original) é submetido ao pipeline.
* **Extração Textual:** A biblioteca PyMuPDF é utilizada em sua capacidade mais básica (via `page.get_text("blocks")`), extraindo apenas texto, posições espaciais primárias e ignorando a estrutura semântica profunda do documento.


* **Segmentação (Chunking):** O fluxo transforma essa extração em representações textuais derivadas (limpeza e fatiamento) baseadas em limites rígidos de caracteres ou tokens.


* **Vetorização:** Os chunks são processados pelo modelo de embeddings do Gemini e indexados nas tabelas vetoriais do Supabase.
* **Recuperação:** A consulta do usuário gera um embedding que é comparado (busca de similaridade semântica) com o banco, retornando os chunks com maior score diretamente para a síntese do LLM.

## 2. Limitações Arquiteturais e Epistemológicas

A auditoria arquitetural que embasa a transição revelou que a V2, embora funcionalmente ágil, apresenta falhas graves para a reprodutibilidade e o rigor da pesquisa científica.

* **O Colapso da Estrutura Documental:** O fluxo da V2 (PDF → extração textual → limpeza → chunk → embedding) sacrifica a integridade do arquivo original. Tabelas são esmagadas em texto linear, destruindo relações cruciais entre células, linhas e cabeçalhos. Figuras, gráficos, fórmulas e lógicas de múltiplas colunas simplesmente desaparecem da representação, impossibilitando sua recuperação estruturada.


* **A Tirania do Chunk:** A V2 trata o chunk como se fosse o próprio documento. O sistema delega o significado metodológico a um limite fixo de tamanho, permitindo que uma quebra operacional divida parágrafos coerentes ou agrupe elementos incompatíveis apenas para caber no limite técnico de tokens.


* **Rastreabilidade Quebrada:** Como o documento é reduzido a sequências de caracteres (*strings*), a proveniência original (onde o elemento estava, a qual seção pertencia, se era uma legenda ou um título) se perde. O pesquisador recebe uma evidência metodológica que não pode ser facilmente ancorada à sua geografia documental original.


* **Recuperação Unidimensional (Cega):** O sistema depende primariamente da similaridade vetorial, convertendo perigosamente *score de similaridade matemática* em *relevância metodológica*. Não há separação rigorosa entre restrições estruturais (ex: filtrar o universo da busca por "Idioma" ou "Autor") e o sinal de relevância textual.


* **Incapacidade de Reprocessamento:** A V2 não possui um modelo "Canônico". Se houver a necessidade de aplicar uma nova estratégia de segmentação, o sistema inteiro é forçado a retornar ao PDF original e repetir todo o processo de extração destrutiva.



## 3. Transição

O motor V2 cumpriu perfeitamente o papel de validar o fluxo base de recuperação aumentada para o grupo de pesquisa, provando a viabilidade técnica da stack (Node.js/Python/Supabase). Contudo, sua fundação baseada no achatamento de PDFs para *strings* impossibilita a evolução analítica da ferramenta. O sistema V2 entra formalmente em fase de obsolescência funcional enquanto a arquitetura composta — orientada à **representação canônica, reprocessabilidade e rastreabilidade total** — é desenhada para a V3.