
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
  xcontent xml
);
```

```sh
PGPASSWORD=postgres psql -h localhost -U postgres obsjats -c "insert into t (xcontent) values ('`cat ../jats_bk/0074-0276/0074-02762008000500017.xml |  sed -e \"s/'/''/g\"`');"

select char_length(xcontent::text) as n,id, xpath('//front//article-title', xcontent) from t

```

Detalhes de xpath e uso de namespace, ver [postgresql.org/docs/current/static/functions-xml](https://www.postgresql.org/docs/current/static/functions-xml.html)...

```perl
  GNU nano 2.5.3                                    File: lix.pl                                                                     Modified  

#!/usr/bin/perl -w

@files = <*.xml>;
$p = "PGPASSWORD=postgres postgres psql -h localhost -U postgres obsjats -c";
foreach $file (@files) {
 print "\n\n $p \"insert into t (file,xcontent) values ('$file','\`cat $file | sed -e \"s/'/''/g\" \`')";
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