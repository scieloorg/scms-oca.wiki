Para atualizar os dados do OpenAlex é necessário que seja realizado o download dos dados utilizando o comando: 

``nohup aws s3 sync "s3://openalex" "openalex-snapshot" --no-sign-request > openalex_sync_DD_MM_2025.log 2>&1 &``

Link para documentação do OpenAlex: https://docs.openalex.org/download-all-data/download-to-your-machine

