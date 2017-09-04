
## Analise de seções e referências
```
COPY (select replace(uri,'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=','') as pmcid from kx.vw_c05_article) TO '/tmp/c05_articles_pmid.csv' DELIMITER ',' CSV HEADER;



select count(*) as n_arts, avg(n_refs) as avg_refs  from kx.vw_c05_article;
 n_arts |      avg_refs       
--------+---------------------
   1444 | 56.1045706371191136


 select count(*) as n_arts,  trim((xpath('//article/body//sec/@sec-type', content))[1]::text) as sectype  from kx.vw_c05_article group by 2 order by 1 desc,2;

```