# Processamentos 

## Carregar artigos da origem para o modelo de artigo

> Parâmetros possíveis de execução:
> `{ "size":null, "loop_size":1000, "institution_id":null, "year":2012}`

Descrição dos parâmetros:

* **size**: A integer to indicate the size of the article to process.
* **loop_size**: A integer that determine the size os each slice to call a sub-task ``load_openalex_article``.
* **institution_id**: A string with the institution to process.
* **year**: A string with the year to process.

Tela de exemplo da área administrativa:

![Screenshot 2023-11-22 at 13 30 29](https://github.com/scieloorg/scms-oca/assets/86991526/a3752da9-6f05-411b-93ad-ae69809b0010)
![Screenshot 2023-11-22 at 13 30 36](https://github.com/scieloorg/scms-oca/assets/86991526/4d87e69f-46a8-4206-9841-78abe6f2ba24)
