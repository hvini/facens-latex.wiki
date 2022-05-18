# Tutoriais

## Criar novo estilo de cabeçalho

De acordo com o [manual de textos técnicos](https://facens.br/mais-informacoes/documentos/) disponibilizado pela biblioteca da FACENS, todas as páginas, partindo da introdução, devem ser númeradas.
Para atender a este requisito podemos utilizar o comando `\textual`, entretanto, com esta solução as páginas impares passam a exibir informações que não são de acordo com o manual.  
Para contornar este problema podemos criar um novo estilo de cabeçalho para as páginas impares.  
No exemplo abaixo definimos um novo estilo chamado `cabecalhopaginaimpar` onde no mesmo são definidos os conteudos do topo na esquerda e meio como vazios e da direita apenas com a numeração. o código deve ser inserido no preâmbulo do documento

```
...
\makepagestyle{cabecalhopaginaimpar}
  \makeoddhead{cabecalhopaginaimpar} %% pagina ímpar ou com oneside
    {}{}{\small\thepage}

...
\begin{document}
...
```

Apos definir o estilo devemos instância-lo depois do inicio do documento.

```
...
\begin{document}
...

\textual
\pagestyle{cabecalhopaginaimpar}

...
```