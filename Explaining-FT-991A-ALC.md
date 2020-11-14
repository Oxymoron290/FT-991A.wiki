# Explaining your transceiver's ALC

## What is ALC?
ALC means "Automatic Level Control". The ALC actuates during transmission only.

Think of ALC as a regulator. For example, something that automatically bucks a strong signal, by reducing the input signal gain/amplification - and keeping the output within a safe maximum threshold (ALC attack). And when this strong signals ceases, the ALC slowly increases the input amplification to allow the output of this weaker signal (ALC release). Usually, ALC is quick to attack, and slow to release. You can notice this behavior in your equipment meter - if you yell "PA!" at the mic, you will see the ALC needle/meter jump quickly and fall slowly. Check this [Maxim's application note](https://pdfserv.maximintegrated.com/en/an/AN3673.pdf) for more details.

Its actuation, thresholds etc are defined on the factory alignment. 

## What's ALC's importance?
It is _very_ important - especially in SSB (USB, LSB) modes, voice or data. It is intended to keep the input signal gain within a safe threshold, avoiding overdrive, signal clipping or even damage to your equipment's transmit stage.

Other than protecting your radio, the ALC meter will provide you a visual cue on how you are driving your equipment so you can adjust your gain settings to an optimal range, given the mode that you are running.

Some equipment takes advantage of the ALC control over the final gain stage and mixes the SWR information with the ALC data, basically injecting the  SWR information into the ALC circuit, and causing the radio to fold-back the transmission power in order to avoid damage.

## How do I set a good ALC?
The ALC is not something that you directly _control_ via knobs - but _influence_ instead. And - surprise - there are different ALC requirements for Voice and Data modes. Keep reading.

### Configuring ALC for Voice
Due to the nature of the human voice and how we perceive it, it is interesting (and optimized in terms of power) to keep the meter within the ALC range, to the point that your peak modulation reaches the _end_ of scale, but does not exceed it. If it is barely tickling the ALC meter, that means that you have way too few gain, crank up the gain.

So - configure your microphone gain to the point that **your meter swings all through the ALC range**, not too shy, not exceeding it - that's the optimal ALC setting for your voice communication.

### Configuring ALC for Data Modes
Digital modes like FT8, PSK, etc - digital modes have entirely different requirements in terms of ALC.

Observe que o teste do ALC é feito com potência máxima, e com um sinal de portadora constante (CW ou RTTY). O resultado esperado é o sinal na beira da faixa do ALC. Por que?
Esse é o teste do rádio em seu máximo nominal, potência máxima, sinal máximo. Neste ponto o ALC está em sua "beira", pronto à iniciar o ataque do sinal que exceder o ponto atual. Se vier um sinal ainda mais forte (overdrive), o ALC atacará o sinal (exemplo acima do grito em um microfone) e reduzirá o sinal, para evitar excesso de potência na etapa de amplificação.
Agora pense no radinho palitado, com ALC "de menos": O rádio não atacará de pronto o sinal excessivo, causando distorções, exacerbando as famosas não-linearidades e além de exceder a capacidade nominal dos componentes da etapa de saída.
Existem ainda alguns rádios que injetam informação de estacionária (SWR) no circuito do ALC, rebaixando a potência do rádio via ALC em caso de estacionária alta. 


## How do I interpret my ALC meter?



## My ALC meter is constant in FM, CW and AM!
Outra informação importante é que você 'trabalha' o ALC para manter dentro da faixa somente em transmissões SSB (LSB ou USB). O ALC para FM e AM (sinais com portadora constante) é configurado pelo técnico no alinhamento do rádio e seu valor é (quase) constante, independente do quanto você coloque de ganho ou grite no microfone - porque AM, FM e CW tem portadora constante, com potência de transmissão constante. É por isso que você não vê indicação de ALC em rádios que somente fazem FM.


Qual é a importância do alinhamento do ALC, que o Yvo sempre faz lá?
Lembre-se de que, muito embora os transístores de etapa final podem ter a possibilidade de operar com uma capacidade superior; os indutores, transformadores, capacitores, trilhas etc não foram projetadas para isso. Resultado? Faiscamento, queima de componente, etc. - já vimos vários vídeos desse tipo de caso por aqui.

Já na etapa de RECEPÇÃO, existe o "Irmão" do ALC, o AGC, ou "Controle Automático de Ganho". O AGC atua quando chega um sinal muito forte na etapa de **recepção**, reduzindo o ganho dos amplificadoers de entrada, para um sinal de entrada forte ser recebido confortavelmente. Com o AGC atuando em um sinal forte reduzindo sua amplificação, pode dificultar a recepção de um sinal mais fraco. Pense você conversando em SSB com uma estação fraca em 7.105 e em 7.107.50 chega um sinal muito forte - É bem possível que o sinal de 7.107 vai atacar o AGC do rádio vai atuar e dificultar seu QSO em 7.105. É por isso que existem filtros estreitos opcionais para o rádio, etc. para que você possa 'estreitar' a faixa de recepção de seu rádio, e estes sinais fortes vizinhos não afetarem (tanto) seu QSO.
O AGC normalmente dá para configurar. Existe o AGC 'Fast' e 'Slow' (rápido/lento).
Em um QSO de fonia, o AGC lento (slow) é mais agradável. Durante a modulação em SSB, existem momentos em que o sinal é baixo ou simplesmente silêncio. A queda lenta do AGC, vai fazer com que esses momentos de pausa ou sinal baixo fiquem mais silenciosos. Já se o AGC cai rapidamente, nessas pausas/sinal baixo, você vai ouvir mais o chiado de 'banda vazia', o ruído de estática. O AGC rápido é interessante para modos digitais - ou em fonia, em sinais muito fracos, quase ali na linha de ruído.

Hope that helps; 73 de PY2RAF.

![](https://rf3.org:8443/q/wink-alc.png)