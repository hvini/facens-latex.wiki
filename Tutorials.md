# Criar novo estilo de cabeçalho

De acordo com o [manual de textos técnicos](https://facens.br/mais-informacoes/documentos/) disponibilizado pela biblioteca da FACENS, todas as páginas, partindo da introdução, devem ser númeradas.
Para atender a este requisito podemos utilizar o comando `\textual`, entretanto, com esta solução as páginas impares passam a exibir informações que não são de acordo com o manual  
Para contornar este problema podemos criar um novo estilo de cabeçalho para as páginas impares  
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

Apos definir o estilo, devemos instância-lo, depois do inicio do documento

```
...
\begin{document}
...

\textual
\pagestyle{cabecalhopaginaimpar}
...
```

# Remover símbolo de menor e maior das urls na referências

Por padrão, o suite de ABNT pra LateX (abnTeX) define que os links na referência comecem com um símbolo de menor e terminem com um símbolo de maior e.g `<http://...>`. Desde a mudança da norma em 2018 (NBR 6023:2018) não é utilizado os sinais para mencionar um link  
Para atender aos requisitos da norma podemos criar um novo arquivo de estilo `.sty`, onde no mesmo são retirados os simbolos do começo e fim de uma url

```
\ProvidesPackage{url6023}

\makeatletter

\@ifpackageloaded{url}{%
\addtociteoptionlist{abnt-url-package=url}
\def\UrlLeft{}
\def\UrlRight{}
\urlstyle{same}}

\makeatother
```

Para que a mudança ocorra devemos importar o novo arquivo dentro do `main.tex`

```
\usepackage{lib/url6032}
```

# Remover a palavra 'citado em' das referências

No manual de textos técnicos da FACENS não se utiliza o `citado em` nas referências por isso devemos retira-lo.
No arquivo `main.tex` é importado um pacote chamado `backref` que faz o papel de inserir o numero da página em que uma citação foi referenciada, para que não seja exibida a numeração basta remover a importação do pacote

```
\usepackage[brazilian,hyperpageref]{backref}
```

Alem da numeração, temos a palavra `citado em` que tambem deve ser retirada. Para isso basta remover a seguinte linha do arquivo `main.tex`

```
\renewcommand{\backrefpagesname}{Citado na(s) página(s):~}
% Texto padrão antes do número das páginas
\renewcommand{\backref}{}
% Define os textos da citação
\renewcommand*{\backrefalt}[4]{
\ifcase #1 %
Nenhuma citação no texto.%
\or
Citado na página #2.%
\else
Citado #1 vezes nas páginas #2.%
\fi}%
```