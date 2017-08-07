
Dica para buscar ISSN de revistas da PLOS: http://api.plos.org/search?q=title:zika ou mais detalhes em http://api.plos.org/solr/examples/

Ref. de procedimentos de recuperação de JATS no PMC: https://opendata.stackexchange.com/a/6503/1313


----

## Criando base
```
PGPASSWORD=postgres psql -h localhost -U postgres
CREATE DATABASE obsjats 
   WITH OWNER = postgres
        ENCODING = 'UTF8'
        TABLESPACE = pg_default
        LC_COLLATE = 'pt_BR.UTF-8'
        LC_CTYPE = 'pt_BR.UTF-8'
	CONNECTION LIMIT = -1
        TEMPLATE template0;
\q

## caso exista um dump mais simples é 
gunzip -c dump.sql.gz | psql -h localhost -U postgres obsjats 
# opcional rm dump.sql.gz
```

Ver `step01-tests.sql`....


## Table a e inserindo xml

```sql
create table t (
  id serial NOT NULL PRIMARY KEY,
  issn int,
  file text,  -- file or DOI
  xcontent xml
);
```

```sh
PGPASSWORD=postgres psql -h localhost -U postgres obsjats -c "insert into t (xcontent) values ('`cat ../jats_bk/0074-0276/0074-02762008000500017.xml |  sed -e \"s/'/''/g\"`');"

select char_length(xcontent::text) as n,id, xpath('//front//article-title', xcontent) from t

```

Detalhes de xpath e uso de namespace, ver [postgresql.org/docs/current/static/functions-xml](https://www.postgresql.org/docs/current/static/functions-xml.html)...

```perl
#!/usr/bin/perl -w

@files = <*.xml>;
$p = "PGPASSWORD=postgres psql -h localhost -U postgres obsjats -c";
foreach $file (@files) {
 print "\n$p \"INSERT INTO t (file,xcontent) VALUES ('$file','\`cat $file | sed -e \"s/'/''/g\" \`')\"";
 #$n--; if (!$n) {last;}
}
```
## PostgreSQL

Se `PGPASSWORD=postgres psql` está funcionando, então é sinal que algo mais simples funcionaria, ver nos tutoriais [env vars](https://www.postgresql.org/docs/9.1/static/libpq-envars.html) e [pgpass](https://www.postgresql.org/docs/current/static/libpq-pgpass.html), validos para o terminal [psql](https://www.postgresql.org/docs/8.3/static/app-psql.html).

```
# se já existir use nano ~/.pgpass
cat > ~/.pgpass
localhost:5432:postgres:postgres:postgres
# digite ^D para sair do cat
chmod 0600 ~/.pgpass
```


Para migrar dados podemos usar a estratégia do [kx_csv2foreign_tables](https://github.com/datasets-br/state-codes/blob/master/kx_csv2foreign_tables.sql) ou pegando localmente os dados no shell,

```sh
PGPASSWORD=postgres psql -h localhost -U postgres obsjats -c \
   "copy mytable from STDIN with delimiter as ','" \
   < ./state-codes/data/br-state-codes.csv
```



  



