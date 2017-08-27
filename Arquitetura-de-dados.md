Revisar com https://github.com/ppKrauss/openCoherence/

## Tabelas e SQL-views básicas
![](https://yuml.me/49988b2d)

```
[Journal|-issn;name;abbrev;info;kx]
[Article|-id;file;content;info;kx]

[Journal]<>--*>[Artigo]

[Journal]1--[kx_Issue|date{bg:orange}]
[kx_Issue]1--[Article]
```
* Artigo: https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/article.html
* Periódico: https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/journal-meta.html
* Fascículo: https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/issue.html

---

Carregando:

```sql
insert into journal (issn,country,name) VALUES (74027, 'br','Memórias do Instituto Oswaldo Cruz');

INSERT INTO article (issn,filename,content)
SELECT issn,file, xcontent FROM t;

CREATE VIEW article_journal AS 
  SELECT a.*, 
         j.country as jou_country, j.name as jou_name, j.abbrev as jou_abbrev, j.info as jou_info
  FROM article a INNER JOIN journal j ON j.issn=a.issn
;
```
