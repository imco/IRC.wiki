## Bases de datos en S3

Bucket público: s3://ircimco/

compranet.db
------------
- Disponible en: s3://ircimco/compranet.db
- Ultima actualización: 2020-03-25 17:06
- El formato es sqlite.
- Las tablas se generaron a partir de archivos descargados del sitio
  de [Datos abiertos de Compranet](https://sites.google.com/site/cnetuc/descargas/), i.e. expedientes2018 corresponde al archivo excel ubicado en [esta liga](https://compranetinfo.hacienda.gob.mx/descargas/cnet/ExpedientesPublicados2018.zip).
- Para simplificar el formateo y el tamaño de la base de datos se
  eliminaron los campos de título y descripción del contrato y
expediente.
- Del campo "Dirección del anuncio" se creo un nuevo campo "Id del
  anuncio" que toma el valor de opportunityId de la dirección original, para poder exportar estos valores para el scraper.
- Las tablas compras2018 y compras2019 aplican un `LEFT JOIN (contratos, expedientes) usando _Codigo del Expediente_, es decir, anexan expedientes a sus respectivos contratos, tomando como referencia estos últimos. Aquellos expedientes sin contrato encontrado serán ignorados.
- Para hacer consultas a la BD se recomienda usar sqlite3 o cualquier otro cliente de sqlite.

compras.tar.gz
--------------
Archivo comprimido que contiene:
- compras2018.csv: Exportado de compranet.db, la tabla compras2018 en formato CSV.
- compras2019.csv: Exportado de compranet.db, la tabla compras2019 en formato CSV.
- para descomprimir el tar.gz, se puede usar la herramienta `tar` disponible en sistemas *NIX o cualquier otro software de compresión de archivos.
