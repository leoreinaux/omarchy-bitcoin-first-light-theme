# Bitcoin First Light

Três gravuras sobre uma pergunta que atravessa a história do Bitcoin. Como duas pessoas que nunca se viram podem concordar sobre o que aconteceu primeiro?

![Genesis](backgrounds/1-genesis.jpg)

## 01 · Genesis — o jornal dentro do bloco

Em 31 de outubro de 2008, Satoshi Nakamoto apresentou uma proposta de dinheiro eletrônico de pessoa para pessoa à [lista Cryptography](https://www.metzdowd.com/pipermail/cryptography/2008-October/014810.html). Uma assinatura permite verificar a autorização de um pagamento. Se alguém autorizar dois pagamentos incompatíveis com o mesmo dinheiro, ainda resta decidir qual vale. Daí a importância de construir uma história comum.

Na seção 3 do [artigo original](https://bitcoin.org/bitcoin.pdf), Satoshi explica a marcação de tempo com um exemplo cotidiano. Publicar em jornal a impressão digital de um documento permite demonstrar depois que aquele documento já existia quando a edição circulou. A seção seguinte leva essa ideia para uma rede distribuída e cita o Hashcash de Adam Back como antecedente da prova de trabalho.

O jornal reaparece de outra maneira em 3 de janeiro de 2009. A primeira transação do bloco gênese contém uma manchete do *The Times* sobre a possibilidade de um segundo socorro aos bancos britânicos. Qualquer pessoa pode encontrar a frase procurando por `pszTimestamp` no [código do Bitcoin Core](https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp). A manchete situa o bloco no tempo. Ler nela uma crítica ao sistema bancário é uma interpretação possível. A frase, por si só, não revela toda a intenção do autor.

Na gravura, um bloco feito de folhas de jornal paira sobre a água. A luz sai das frestas. O papel reúne as duas aparições do jornal, primeiro como exemplo no artigo e depois como vestígio de uma data no próprio registro.

![Relay](backgrounds/2-relay.jpg)

## 02 · Relay — as luzes do outro lado

Em 8 de janeiro de 2009, na data registrada pelo [arquivo da lista](https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html), Satoshi anunciou a versão 0.1 do software. Anos depois, em [Bitcoin and me](https://bitcointalk.org/index.php?topic=155054.0), Hal Finney contou como rodou o programa, reportou falhas e recebeu dez bitcoins de Satoshi em um teste. O relato mostra a escala humana da rede nascente. Havia alguém do outro lado disposto a instalar um programa experimental e responder.

A seção 5 do [artigo](https://bitcoin.org/bitcoin.pdf) descreve uma rede em que as mensagens podem chegar em ordens diferentes. Dois blocos válidos às vezes surgem quase juntos. Cada nó pode ver um deles primeiro. Entre os caminhos que passam pelas suas regras de validação, o nó segue aquele com mais trabalho acumulado. O [guia de desenvolvimento](https://developer.bitcoin.org/devguide/block_chain.html) explica por que blocos antes considerados parte da história principal podem ficar de fora dela.

Por isso a segunda gravura não tem uma torre de comando. Cada janela acesa sugere uma máquina que recebe, verifica e retransmite. As pontes oferecem caminhos alternativos. É um arquipélago imaginário inspirado nos rios, recifes e pontes do Recife.

![Ten Minutes](backgrounds/3-ten-minutes.jpg)

## 03 · Ten Minutes — o relógio da maré

Na rede principal, o intervalo-alvo entre blocos é de 600 segundos. O mecanismo de ajuste de dificuldade considera períodos de 2.016 blocos, cerca de duas semanas no ritmo previsto. Um bloco individual pode chegar em segundos ou demorar muito mais que dez minutos. As faixas regulares do sol e as ondas irregulares do mar dão forma a essa diferença entre meta e experiência. Consulte os parâmetros da rede principal no [Bitcoin Core](https://github.com/bitcoin/bitcoin/blob/master/src/kernel/chainparams.cpp) e a descrição do [ajuste de dificuldade](https://developer.bitcoin.org/devguide/block_chain.html#proof-of-work).

Há também um relógio mais lento. O [anúncio da versão 0.1](https://www.metzdowd.com/pipermail/cryptography/2009-January/014994.html) apresentou uma emissão de aproximadamente 21 milhões de unidades, em etapas de cerca de quatro anos. O código mede cada etapa em 210 mil blocos. A cada etapa cai pela metade o subsídio de novas moedas por bloco. As taxas das transações são outra parcela da remuneração. A distinção importa porque o calendário é uma estimativa, enquanto a altura do bloco determina a mudança.

## Da moeda ao pigmento

O laranja veio depois do software. Em 1º de novembro de 2010, o participante [bitboy publicou no fórum](https://bitcointalk.org/index.php?topic=1631.0) uma série de elementos gráficos. O [Bitcoin Design Guide](https://bitcoin.design/guide/getting-started/visual-language/) documenta o uso do laranja #F7931A e a rotação de 14 graus do B naquela versão. Aqui a cor aparece como brasa, janela e sol. As linhas sobre a água lembram o guilhochê das cédulas impressas. As três imagens foram criadas para o tema sem reproduzir o emblema.

## Preto e laranja

Inspirada na paleta do Matrix, esta edição usa o laranja do Bitcoin no texto principal e no foco. As variações de luminosidade e saturação distinguem os elementos da interface. No terminal, erros e remoções ficam quase brancos, enquanto adições ficam em damasco. Em diferenças de código, os sinais de mais e menos ajudam a identificar cada alteração.

| Cor | Hex | Função |
|---|---|---|
| Preto quente | #090603 | Fundo do terminal |
| Laranja de 2010 | #F7931A | Texto principal, foco e início do gradiente da borda ativa |
| Cobre | #C87820 | Texto secundário |
| Laranja queimado | #582B06 | Fundo da seleção |
| Damasco | #FFCD89 | Adições |
| Marfim | #FFF3E2 | Erros e remoções |

O contraste do texto principal sobre o fundo é de 8,8:1. Na seleção, chega a 9,7:1. As imagens foram geradas com ImageGen em 1672 × 941 e ampliadas para 3840 × 2160 (4K UHD) com filtro Lanczos.

## Uso no Omarchy

Com a pasta bitcoin-first-light em ~/.config/omarchy/themes/, execute `omarchy theme set bitcoin-first-light`. Para alternar entre as gravuras, use `omarchy theme bg next`.
