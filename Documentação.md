**1. Engenharia de Requisitos** <br>
As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As maquinas mantem uma soma total da quantidade de dinheiro que foi coletada durante a operação de cada cliente, possibilitando assim verificar a necessidade de troco.  <br>
**1.1 Catálogo dos Atores**
<table>
<th>Ator</th>
<th>Descrição</th>
</th>
<tr>
<td>Cliente</td>
<td>Usuario da maquina de vender bilhetes</td>
</tr>
</table>
**1.2 Diagrama dos Casos de Uso**<br>
![](https://github.com/Danielkm06/Source-Code-Inspection/blob/master/img/CasoDeUso.jpg)<br>
**1.3 Especificação dos Casos de Uso**
**1.3.1 CSU01 – Inserir dinheiro**
<table>
<tr><th>Identificador</th> <td>CSU01</td></tr>
<tr><th>Nome</th> <td>Inserir dinheiro</td></tr>
<tr><th>Atores</th> <td>Cliente</td></tr>
<tr><th>Sumário</th> <td>Uma quantia de dinheiro é inserida na máquina.<br> É importante
ressaltar que essa quantia sempre é <br>representada por uma única
nota de papel-moeda por vez.</td></tr>
<tr><th>Complexidade</th> <td>Médio</td></tr>
<tr><th>Regras de Negócio</th> <td>N/D</td></tr>
<tr><th>Pré-condições</th><td> N/D</td></tr>
<tr><th>Pós-condição</th> <td> A maquina irá somar o valor inserido pelo cliente<br> ainda não considerando se o mesmo irá<br> solicitar alguma forma de troco.</td></tr>
<tr><th>Pontos de Inclusão</th><td> N/D</td></tr>
<tr><th>Pontos de Extensão</th> <td>N/D</td></tr>
</table><br>
<table>
<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td>1. O Cliente insere uma nota de papelmoeda por vez.
</td><td></td></tr>
<tr><td></td><td>2. O Sistema mostra uma mensagem<br>
informando para o Cliente aguardar<br>
alguns instantes.</td></tr>
<tr><td></td><td>3. O Sistema valida a nota de papel-moeda<br>
inserida.</td></tr>
<tr><td></td><td>4. O Sistema adiciona o valor ao saldo<br>
disponível.</td></tr>
<tr><td></td><td>5. O Sistema informa que a nota de papelmoeda<br>
foi aceita.</td></tr>
<tr><td></td><td>6. O sistema informa o saldo atual. Caso<br>
de Uso é encerrado.</td></tr>
</table>
<table>
<tr><th colspan="2">Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.
</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td></td><td>1. O Sistema devolve a nota de papelmoeda.</td></tr>
<tr><td></td><td>2. Enquanto o Cliente não retirar a nota de<br>
papel-moeda, o Sistema informa que a<br>
nota de papel-moeda é inválida.
</td></tr>
<tr><td>3. O Cliente retira a nota de papel-moeda</td><td></td></tr>
<tr><td></td><td>4. Volta ao passo 6 do Fluxo Principal.</td></tr>
</table><br>

<b>1.3.2 CSU02 – Solicitar bilhete</b>

<table>
<tr><th>Identificador</th><td>CSU02</td></tr>
<tr><th>Nome</th><td>Solicitar bilhete</td></tr>
<tr><th>Atores</th><td>Cliente</td></tr>
<tr><th>Sumário</th><td>Um único bilhete de transporte é impresso.</td></tr>
<tr><th>Complexidade</th><td>Fácil</td></tr>
<tr><th>Regras de Negócio</th><td>N/D</td></tr>
<tr><th>Pré-condições </th><td>N/D</td></tr>
<tr><th>Pós-condição </th><td>Um bilhete é impresso e seu valor é debitado<br> 
do saldo disponível.</td></tr>
<tr><th>Pontos de Inclusão </th><td>N/D</td></tr>
<tr><th>Pontos de Extensão </th><td>N/D</td></tr>
</table>

<table>
<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td>1. O Cliente solicita impressão do bilhete<br>
de transporte.</td><td></td></tr>
<tr><td></td><td>2. O Sistema verifica o saldo e emite o<br>
bilhete.</td></tr>
<tr><td></td><td>3. O sistema informa o saldo atual. Caso<br>
de Uso é encerrado.</td></tr>
</table>

<table>
<tr><th colspan="2">Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.
</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td></td><td>1. O Sistema informa que o saldo é<br>
insuficiente.</td></tr>
<tr><td></td><td>2. Volta ao passo 3 do Fluxo Principal.
</td></tr>
</table><br>

<b>1.3.2 CSU03 – Solicitar troco</b>

<table>
<tr><th>Identificador</th><td> CSU03</td></tr>
<tr><th>Nome</th><td> Solicitar troco</td></tr>
<tr><th>Atores</th><td> Cliente</td></tr>
<tr><th>Sumário </th><td>O troco é devolvido. Vale ressaltar que o troco também é em<br>
nota de papel-moeda.</td></tr>
<tr><th>Complexidade</th><td> Fácil</td></tr>
<tr><th>Regras de Negócio </th><td>N/D</td></tr>
<tr><th>Pré-condições </th><td>N/D</td></tr>
<tr><th>Pós-condição</th><td> O valor em nota de papel-moeda é devolvido e o saldo<br>
disponível é zerado.</td></tr>
<tr><th>Pontos de Inclusão</th><td> N/D</td></tr>
<tr><th>Pontos de Extensão</th><td> N/D</td></tr>
</table><br>

<table>
<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><th>Ações do Ator</th><th> Ações do Sistema</th></tr>
<tr><td>1. O Cliente solicita devolução do saldo<br>
restante como troco.</td><td></td></tr>
<tr><td></td><td>2. O Sistema verifica o saldo e devolve a<br>
quantidade do saldo em notas de papelmoeda.</td></tr>
<tr><td></td><td>3. O Sistema zera o valor do saldo.</td></tr>
<tr><td></td><td>4. O sistema informa o saldo atual. Caso<br>
de Uso é encerrado.</td></tr>
</table>

<b>1.4 Protótipos
<br>
1.4.1 Tela principal
<br>
![](https://github.com/Danielkm06/Source-Code-Inspection/blob/master/img/TelaPrincipal.jpg)
<br>
2 Projeto Orientado a Objetos
<br>
2.1 Diagrama de Classes Principal
<br>
![](https://github.com/Danielkm06/Source-Code-Inspection/blob/master/img/DiagramaClasse.jpg)
<br>
2.2 Diagrama de Classes de interação
<br>
![](https://github.com/Danielkm06/Source-Code-Inspection/blob/master/img/DiagramaInteração.jpg)
<br>
2.3 Diagrama de Seqüência – Inserir dinheiro
<br>
![](https://github.com/Danielkm06/Source-Code-Inspection/blob/master/img/SeqInserir.jpg)
<br>
2.4 Diagrama de Seqüência – Solicitar bilhete
<br>
![](https://github.com/Danielkm06/Source-Code-Inspection/blob/master/img/SeqSolicitar.jpg)
<br>
2.5 Diagrama de Seqüência – Solicitar troco
<br>
![](https://github.com/Danielkm06/Source-Code-Inspection/blob/master/img/SeqTroco.jpg)
<br>
</b>
<br><br>
É importante salientar que estes diagramas representam apenas o fluxo principal dos casos
de uso.