* Planilha para preview das familias e para revisão das escalas de openness, [aqui](https://docs.google.com/spreadsheets/d/1kPSKTyK9Vo4wbI9D1U5UJ3WKeTaWBU17vzzx0CHBR-4/edit#gid=1857539945)

* IMPORTANTE https://www.ncbi.nlm.nih.gov/books/NBK159964/

----

Origem do Observatório JATS: https://github.com/ppKrauss/giaia-compilacao
marcacao extra para identificação de locais e de espécies. https://zenodo.org/record/804247#.WbSlRnWGM8o

validação e filtros para relato de validação: Schematron, http://jats4r.org/schematron-a-handy-xml-tool-thats-not-just-for-villains

JATS

* Full-tag samples https://www.ncbi.nlm.nih.gov/pmc/pmcdoc/tagging-guidelines/article/style.html
* ...
* Diversas revistas são fornecidas em XML fora do PMC, de modo que se pode confirmar a confiabilidade do XML depositado... por exemplo PLOS e beilstein, ex. http://www.beilstein-journals.org/bjoc/content/xml/1860-5397-12-276.xml
* ..

Similaridade de textos
* Mais citado é o Similar Check, https://www.crossref.org/services/similarity-check/ . Vide parceria com http://www.ithenticate.com/products/crossref-similarity-check

* Ver também, demo, https://www.quetext.com/

----

* O Texture foi lançado!  [blog.scielo.org/blog/2017/08/02](http://blog.scielo.org/blog/2017/08/02/texture-um-editor-de-manuscritos-cientificos-aberto-publicado-originalmente-no-periodico-elife-em-julho2017/#.WaWjb3WGM8p)
* Complemento de metadados a partir do ISSN-L. Exemplo http://xissn.worldcat.org/webservices/xid/issn/1676-2339?method=getMetadata&format=json  retorna Title: "Diário oficial da União. Seção 1", Publisher: "Brasília : Imprensa Nacional". Recolher do primeiro item da listagem os campos "issnl" para confirmar, "publisher", "form" e "title". Para "form" ver http://xissn.worldcat.org/xissnadmin/doc/api.htm#issnmetadata (JB=Printed serial, JC=Serial distributed electronically by carrier, JD=Electronic serial distributed online, MA=Microform).


* Otimo link sobre o tema *REVISÃO SISTEMÁTICA* http://blog.fastformat.co/revisao-sistematica-da-literatura-o-que-e-como-fazer/

* A melhor forma de depurar listas de referências é o Crossref, que oferece [ótima API aqui](https://github.com/CrossRef/rest-api-doc/blob/master/rest_api.md). Com por exemplo  título/ano, ou auto(es)/ano, fica fácil fazer consulta com uma query.

* Links interessantes:
 * O mesmo artigo aleatório "Successful crosses between ..." com seu XML sendo paresentado em layouts diferentes:

   * PMC: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4612608/?report=classic
   * SciELO: http://www.scielo.br/scielo.php?script=sci_arttext&pid=S1415-47572015000300353&lng=en&tlng=en

 * wayta: canonização de nomes de organizações. "what are you talking about?", http://wayta.scielo.org/
    * uma implementação PG. https://github.com/ppKrauss/sql-term

 * ... Comparação e mapeamento HTML5-JATS
   * https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sec.html
   * https://developer.mozilla.org/en-US/docs/Web/HTML/Element/section
   * ... https://github.com/ppKrauss/HTML5-onlyContent


## Licensas

* fornecedor do Github https://choosealicense.com/appendix/

## Outros conceitos

* _Cyberinfrastructure_ https://en.wikipedia.org/wiki/Cyberinfrastructure
* Proveniência de dados: [cadeia de custódia](https://en.wikipedia.org/wiki/Chain_of_custody), [fungibilidade](https://pt.wikipedia.org/wiki/Fungibilidade)