# GNUPlot

***

![graph1](http://www.gnuplot.info/figs/front2.png) ![graph2](http://www.gnuplot.info/figs/gaussians.png)

O melhor utilitário de representação gráfica para Linux

Site oficial: [GNUPlot](http://www.gnuplot.info/)

# Instalação simples

```sh
apt-get -f install gnuplot5
```

Caso queria gráficos com qualidade vetorial, então siga a Instalação avançada

# Instalação avançada

## Dependências

Os pacotes necessários são:

+ automake
+ checkinstall
+ libx11-dev
+ libxt-dev
+ libgd2-xpm-dev
+ liblua5.2-dev
+ libcairo2-dev
+ libpango1.0-dev
+ libreadline6-dev
+ libwxgtk3.0-dev
+ libcerf-dev

você pode copiar e colar no seu terminal a seguinte linha:

```sh
root@dexter:~/Downloads# apt-get -f install automake checkinstall libx11-dev libxt-dev libgd2-xpm-dev \
liblua5.2-dev libcairo2-dev libpango1.0-dev libreadline6-dev libwxgtk3.0-dev libcerf-dev
```
Mas atenção, pode acontecer que você já tenha algum desses pacotes e seu Linux ignore a instalação de outros pacaotes. Caso isso aconteça, instale separadamente pacote por pacote. :sweat_smile:

## Configurações preliminares

Após ter instalado **todas** as depêndencias necessárias, é preciso criar dois *links* simbólicos. Acredito (:thought_balloon:) que para a maioria dos sistemas Linux o diretório não muda, estão basta copiar as seguintes linhas:

```sh
root@dexter:~/Downloads# ln -s /usr/lib/x86_64-linux-gnu/pkgconfig/lua5.2.pc /usr/lib/pkgconfig/lua.pc
root@dexter:~/Downloads# ln -s /usr/lib/x86_64-linux-gnu/liblua5.2.so /usr/lib/liblua.so
```
## Configuração final

Agora (ou antes, tanto faz  :stuck_out_tongue:) você deve fazer o *download* do código do programa:

### Download

Versão [5.0.2](http://sourceforge.net/projects/gnuplot/files/)

### Instalando

Abra um terminal e vá até onde o *download* foi salvo. Para descompactar você pode utilizar o seguinte comando:

```sh
~/Downloads$ tar -zxvf gnuplot-5.0.3.tar.gz
```

Configure:

```sh
~/Downloads$ cd gnuplot-5.0.3
~/gnuplot-5.0.3$ ./configure --with-lua=yes --with-texdir=/usr/share/texmf/tex/latex/gnuplot \
--with-wx-single-threaded --with-cairo > log.txt
```
Se você estiver se perguntando "por que tem `> log.txt` ?" Este último parâmetro quer dizer que vou "jogar" toda a saída do `./configure` para o arquivo `log.txt`. Talvez você já sabia disso, mas o que você não sabe é que com esse parâmetro podemos identificar melhor as bibliotecas que estão faltando! Por exemplo:

```sh
configure: WARNING:
Package requirements (Qt5Core Qt5Gui Qt5Network Qt5Svg Qt5PrintSupport) were not met:

No package 'Qt5Core' found
No package 'Qt5Gui' found
No package 'Qt5Network' found
No package 'Qt5Svg' found
No package 'Qt5PrintSupport' found
```

Seria um pouco difícil de achar o erros sem o `> log.txt`, pois esta mensagem estaria junto com todas as outras do  
`./configure`. Se este erro aparecer para você, então configure de outro modo:

```sh
~/Downloads$ cd gnuplot-5.0.3
~/gnuplot-5.0.2$ ./configure --with-lua=yes --with-texdir=/usr/share/texmf/tex/latex/gnuplot \
--with-wx-single-threaded --with-cairo --with-qt=no > log.txt
```

ou

```sh
~/Downloads$ cd gnuplot-5.0.3
~/gnuplot-5.0.2$ ./configure --with-lua=yes --with-texdir=/usr/share/texmf/tex/latex/gnuplot \
--with-wx-single-threaded --with-cairo --with-qt=qt4 > log.txt
```


 :bangbang: O importante é achar o caminho correto para o diretório **gnuplot** dentro do diretório **latex**

```sh
~/gnuplot-5.0.3$ make
```

Neste ponto acontecem muitos erros!

Por fim:

```sh
root@dexter:~/gnuplot-5.0.3# make install
```

# Teste

## Visual

```sh
root@dexter:~/gnuplot-5.0.3$ gnuplot
```

A seguinte mensagem deve aparecer:

```
	G N U P L O T
	Version 5.0 patchlevel 3    last modified 2015-12-24 

	Copyright (C) 1986-1993, 1998, 2004, 2007-2015
	Thomas Williams, Colin Kelley and many others

	gnuplot home:     http://www.gnuplot.info
	faq, bugs, etc:   type "help FAQ"
	immediate help:   type "help"  (plot window: hit 'h')

Terminal type set to 'qt'
gnuplot>
```

Para um teste rápido, digite `test` e um gráfico deve aparecer

![test-graph](https://github.com/RafaelDexter/GNUPlot/blob/master/img/test.png)

## TiKZ

Siga a sequência de comandos

1

```
Terminal type set to 'qt'
gnuplot> set term tikz fulldoc
Terminal type set to 'tikz'
Options are 'latex nopreamble color standalone nogparrows notikzarrows nogppoints picenvironment nooriginreset bitmap rgbimage noclip notightboundingbox noexternalimages '
```

2

```
gnuplot> set output "nome.tex"
```

3

```
gnuplot> test
```

4

```
gnuplot> q
```

5

```
~/gnuplot-5.0.2$ pdflatex nome.tex && evince nome.pdf
```

Se tudo der certo, um gráfico idêntico ao anterior aparecerá, porém este será
no formato `.pdf` .

:alien: