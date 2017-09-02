Falta incluir as URLs redirecionadas, mudando apenas atributo para "original".

Falta incluir a coluna "last_accessed_date" (ver nome na wikipedia refs) com data iso, para confirmar se URL ainda válida... Mas independente disso 


```sql
create table lix as 
 SELECT name, interpretation, url_type, lang, is_trans, is_cool, 
       trim( regexp_replace(url,'^https?://(www.)?','') , '/ ') as url,
       array_to_string(array_agg( DISTINCT regexp_replace(url,'(^https?://(www.)?).+$','\1') ),' ') as prefixes
 FROM license_url
 GROUP BY  1, 2, 3, 4, 5, 6, 7
 ORDER BY 1
;
COPY lix  TO '/tmp/license_url' DELIMITER ',' CSV HEADER;
```

Outros lembretes:
* proveniencia = http://schema.org/isBasedOn http://schema.org/isBasedOnUrl
* passagem livre, acesso livre = http://schema.org/isAccessibleForFree
* descritor de site = http://schema.org/URL

