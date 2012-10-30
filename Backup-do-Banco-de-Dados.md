Os backups do banco de dados de produção são guardados no S3 (`redu-backup/production_backup/`). Estes são guardados encriptados, para desencriptá-los basta rodar o comando abaixo:

```
redu$ bin/backup decrypt --encryptor openssl --base64 --salt --in backup/.tmp/2012.10.30.13.53.45.production_backup.tar.enc --out backup/2012.10.30.13.53.45.production_backup.tar --password-file pass.txt 

``` 

`pass.txt` é um arquivo de texto contendo a senha para desencriptação. Esta senha pode ser encontrada no arquivo de configuração do backup (`redu/backup/models/production_backup`).