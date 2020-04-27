# Modos de scraping

### Rango

```bash
$ ./scraper -inicio 100 -fin 101
2020/03/02 17:38:30 ended exp: 100
2020/03/02 17:38:30 getting new session
2020/03/02 17:38:50 ended exp: 101
```

### Lista de ids

```bash
$ echo "105\n109\n110" >> algunos.txt
$ ./scraper -ids algunos.txt    
cargando lista de ids de archivo
2020/03/02 17:40:22 ended exp: 105
2020/03/02 17:40:22 getting new session
2020/03/02 17:40:43 ended exp: 109
2020/03/02 17:40:45 ended exp: 110
```
