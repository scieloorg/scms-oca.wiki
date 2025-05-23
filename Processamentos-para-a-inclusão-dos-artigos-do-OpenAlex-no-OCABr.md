Para inclusão dos dados do OpenALex no projeto OCABr é necessário que seja executado comandos de linha de comando. 

Esse comandos deve seguir uma sequência levando em consideração a dependência entre os dados e as índices auxiliares. 

A começar pelos índices auxiliares: 

```
python manage.py runscript create_auxiliary_indexes
```

Esse script irá criar os índices: 

* regionsbra
* regionscon
* thematicareas

Para criar os registros de documentos do OpenALex é necessário executar o seguinte comando: 

```
# Com multiprocessing ativado
python manage.py runscript process_works --script-args /caminho/.jsonl 1 4 INFO False

# Sem multiprocessing
python manage.py runscript process_works --script-args /caminho/.jsonl 10 2 DEBUG True

# Somente o obrigatório (mínimo)
python manage.py runscript process_works --script-args /caminho/.jsonl
```

Para termos os dados do OpenAlex e organizar os dados para processamento é necessário seguir os seguintes passos:

1. Baixar a fotografia completa do OpenAlex com o seguinte comando: 
```
aws s3 sync "s3://openalex/data/works" "openalex-snapshot" --no-sign-request
```
2. Executar o script para consolidar os registros por ano: 

```
Uso:
python manage.py runscript group_by_year --script-args <data_dir> <out_dir> <start_year> <end_year> <processes> <log_level>

python manage.py runscript  group_files_works_by_year --script-args /caminho/openalex/snapshot 2020 2024 1 DEBUG
```



