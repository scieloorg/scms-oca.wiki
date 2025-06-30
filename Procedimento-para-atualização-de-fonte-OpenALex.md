Para atualizar os dados do OpenAlex é necessário que seja realizado o download dos dados utilizando o comando: 

``nohup aws s3 sync "s3://openalex" "openalex-snapshot" --no-sign-request > openalex_sync_DD_MM_2025.log 2>&1 &``

Link para documentação do OpenAlex: https://docs.openalex.org/download-all-data/download-to-your-machine

Para agrupar os dados por ano, exemplo do ano 2020: 

``nohup python transform.py group --data-dir /var/www/ocabr/data/openalex-snapshot/data/works/ --out-dir /var/www/ocabr/data/ --start-year=2020 --end-year=2020 --processes 1 &``



