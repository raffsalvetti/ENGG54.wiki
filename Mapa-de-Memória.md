O Kit C5502 eZdsp dá suporte a memória DARAM implementada no chip, SDRAM externa ao chip, e a acesso do controlador Ethernet usando mapa de memória. O endereçamento para cada um desses blocos de memória são mostrados abaixo.

<table class="tg">
  <tr>
    <th class="tg-0lax">Endereço</th>
    <th class="tg-0lax">Bloco de Memória</th>
  </tr>
  <tr>
    <td class="tg-buh4">000000h</td>
    <td class="tg-buh4">DARAM0 (8K Bytes)</td>
  </tr>
  <tr>
    <td class="tg-0lax">002000h</td>
    <td class="tg-0lax">DARAM1 (8K Bytes)</td>
  </tr>
  <tr>
    <td class="tg-buh4">004000h</td>
    <td class="tg-buh4">DARAM2 (8K Bytes)</td>
  </tr>
  <tr>
    <td class="tg-0lax">006000h</td>
    <td class="tg-0lax">DARAM3 (8K Bytes)</td>
  </tr>
  <tr>
    <td class="tg-buh4">008000h</td>
    <td class="tg-buh4">DARAM4 (8K Bytes)</td>
  </tr>
  <tr>
    <td class="tg-0lax">00A000h</td>
    <td class="tg-0lax">DARAM5 (8K Bytes)</td>
  </tr>
  <tr>
    <td class="tg-buh4">00C000h</td>
    <td class="tg-buh4">DARAM6 (8K Bytes)</td>
  </tr>
  <tr>
    <td class="tg-0lax">00E000h</td>
    <td class="tg-0lax">DARAM7 (8K Bytes)</td>
  </tr>
  <tr>
    <td class="tg-buh4">010000h</td>
    <td class="tg-buh4">External-CE0 Space - SDRAM</td>
  </tr>
  <tr>
    <td class="tg-0lax">400000h</td>
    <td class="tg-0lax">External-CE1 Space - Not Used</td>
  </tr>
  <tr>
    <td class="tg-buh4">800000h</td>
    <td class="tg-buh4">External-CE2 Space - Not Used</td>
  </tr>
  <tr>
    <td class="tg-0lax">C00000h</td>
    <td class="tg-0lax">External-CE3 Space - Ethernet</td>
  </tr>
</table>