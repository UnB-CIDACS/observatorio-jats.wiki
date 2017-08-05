As [referências deste artigo](http://www.thelancet.com/journals/lancet/article/PIIS0140-6736(17)31368-5/references) foram listadas manualmente  [nesta planilha](https://docs.google.com/spreadsheets/d/1-URKTPY1t4o5SIhbuXGCd2mrcnrkH048IbktEU_kl3M).  O script PHP abaixo permite faz de forma automatizada:

```php
$DOIs = ['10.1016/S1473-3099(16)30318-8', '10.1038/nature22401'];

foreach ($DOIs as $doi) {
   $htm = file_get_contents("http://doi.org/$doi");  // ver primeiro  URL redirecionada
   print "\n\n-----\n$htm";
}
```

-----

Exemplo de extração a partir do ftp PMC, em `tar -xvf comm_use.C-H.xml.tar.gz Can_J_Infect_Dis_Med_Microbiol`.
