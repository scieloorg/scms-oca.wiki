# Processamentos 

## Carrega dados do OpenALex para o modelo de ``origem artigos``(SourceArticle)
### 

> Parâmetros possíveis de execução:
> `{"date": 2012, "length": null, "country": "BR"}`

Descrição dos parâmetros:

* **date**: A integer representing the date range in the format 'YYYY'.
* **length**: A integer that determine the quantity of item to be get from OpenAlex.
* **country**: A string represent the code of country to be get from OpenAlex.

Tela de exemplo da área administrativa:

![Screenshot 2023-11-22 at 13 56 14](https://github.com/scieloorg/scms-oca/assets/86991526/16ce30fc-7fcd-4694-b1ee-3a7602766f40)

![Screenshot 2023-11-22 at 13 56 21](https://github.com/scieloorg/scms-oca/assets/86991526/7e66c953-59a3-4c29-8d7c-158029e28112)


## Carrega artigos da origem para o modelo de artigo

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


## Carrega todos os concepts(conceitos) do OpenALex

> Parâmetros possíveis de execução:
> `{ "delete":true}`


Descrição dos parâmetros:

* **delete**: A boolean to remove all concept before process, **attention** any data that refere concepts will lost the reference.


## Carrega todas as instituições do OpenAlex(SourceInstitution)

> Parâmetros possíveis de execução:
> `{"length": null, "country":null}`

Descrição dos parâmetros:

* **length**: A integer to indicate the size of the institutions to process.
* **country**: A string represent the code of country to be get from OpenAlex.


Tela de exemplo da área administrativa:

![Screenshot 2023-11-22 at 15 02 28](https://github.com/scieloorg/scms-oca/assets/86991526/a1cfa736-957d-416b-bcb2-4b1cd947d0f4)
![Screenshot 2023-11-22 at 15 02 35](https://github.com/scieloorg/scms-oca/assets/86991526/1c94ba2c-a6d8-40e1-bece-181b3980cef2)


## Atualiza a relação entre o modelo de instituição e as instituições do OpenALex

> Parâmetros possíveis de execução:
> `{"source":"MEC"}`


Tela de exemplo da área administrativa:

![Screenshot 2023-11-22 at 15 21 53](https://github.com/scieloorg/scms-oca/assets/86991526/ef88ab31-fb5a-4e35-b063-8c8ffbd7fb94)
![Screenshot 2023-11-22 at 15 21 59](https://github.com/scieloorg/scms-oca/assets/86991526/35d5e5cd-1a2b-4851-9463-763ef089564b)

