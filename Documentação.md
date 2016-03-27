**1. Engenharia de Requisitos** <br>
As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
sua operação. <br>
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
nota de papel-moeda.</td></tr>
<tr><th>Complexidade</th> <td>Médio</td></tr>
<tr><th>Regras de Negócio</th> <td>N/D</td></tr>
<tr><th>Pré-condições</th><td> N/D</td></tr>
<tr><th>Pós-condição</th> <td>O valor inserido é adicionado ao saldo total disponível.</td></tr>
<tr><th>Pontos de Inclusão</th><td> N/D</td></tr>
<tr><th>Pontos de Extensão</th> <td>N/D</td></tr>
</table><br>
<table>
<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><th>Ações do Ator</th><th>Ações do Sistema</th></tr>
<tr><td>1. O Cliente insere uma nota de papelmoeda.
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

**1.3.2 CSU02 – Solicitar bilhete**

<table>
<tr><th></th><td></td></tr>
<tr><th></th><td></td></tr>
<tr><th></th><td></td></tr>
<tr><th></th><td></td></tr>
</table>







