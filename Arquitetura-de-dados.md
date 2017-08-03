
## Tabelas e SQL-views básicas
![](https://yuml.me/49988b2d)

```
[Periodico|-issn;name;abbrev;info;kx]
[Artigo|-id;file;content;info;kx]

[Periodico]<>--*>[Artigo]

[Periodico]1--[kx_Fasciculo|date{bg:orange}]
[kx_Fasciculo]1--[Artigo]
```

