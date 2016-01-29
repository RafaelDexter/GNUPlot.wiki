Tentarei aqui ajudar com alguns erros na instalação do [GNUPlot](https://github.com/RafaelDexter/GNUPlot/wiki/GNUPlot).

# Índice
+ [Dependências](https://github.com/RafaelDexter/GNUPlot/wiki/ERROR#depend%C3%AAncias)
+ [Configurações preliminares](https://github.com/RafaelDexter/GNUPlot/wiki/ERROR#configura%C3%A7%C3%B5es-preliminares)
+ [Configuração final](https://github.com/RafaelDexter/GNUPlot/wiki/ERROR#configura%C3%A7%C3%A3o-final)
  + [Make](https://github.com/RafaelDexter/GNUPlot/wiki/ERROR#make)

## Dependências
Nada... :swimmer:

## Configurações preliminares
Nada... :swimmer:

## Configuração final

### Make

 :black_square_button: **Makefile:911: recipe for target 'term.o' failed**

Provavelmente o **GNUPlot** não encontrou o diretório:

```
/usr/share/texmf/tex/latex/gnuplot
```

Verifique o diretório! Pode ser também que não tenha o pacote `gnuplot-tex`  :package:
tente instalá-lo.