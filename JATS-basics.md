
## Criando base
```
PGPASSWORD=postgres psql -h localhost -U postgres
CREATE DATABASE obsjats;
\q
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

## PostgreSQL

Se `PGPASSWORD=postgres psql` está funcionando, então é sinal que algo mais simples funcionaria, ver nos tutoriais [env vars](https://www.postgresql.org/docs/9.1/static/libpq-envars.html) e [pgpass](https://www.postgresql.org/docs/current/static/libpq-pgpass.html), validos para o terminal [psql](https://www.postgresql.org/docs/8.3/static/app-psql.html).

