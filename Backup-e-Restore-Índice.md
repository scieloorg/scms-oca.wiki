
Acesse a pasta do projeto es_utils. 

Para realizar o backup utilize o seguinte comando: 

```
./backup.sh https://node01-elk.scielo.org:9200 elastic:senha
```

Para realizar o restore utilize o seguinte comando: 


```
./restore.sh https://node01-elk.scielo.org:9200 elastic:senha snapshot_20240523_101512
```