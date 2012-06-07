Pin Layout
----------

We need to connect the Wiznet board and the SD breakout board to the Arduino Pro Mini using the SPI pins.

<table>
<thead>
<tr><th>Arduino</th><th>SD</th><th>Wiznet</th><th>Other</th></tr>
</thead>
<tbody>
<tr><td>3</td><td></td><td></td><td>Button</td></tr>
<tr><td>4</td><td>CS</td><td></td><td></td></tr>
<tr><td>5</td><td></td><td></td><td>Green LED</td></tr>
<tr><td>6</td><td></td><td></td><td>Amber LED</td></tr>
<tr><td>7</td><td></td><td></td><td>Red LED</td></tr>
<tr><td>8</td><td></td><td></td><td>Printer TX</td></tr>
<tr><td>9</td><td></td><td></td><td>Printer RX</td></tr>
<tr><td>10</td><td></td><td>J2/4</td><td></td></tr>
<tr><td>11</td><td>DI</td><td>J1/1</td><td></td></tr>
<tr><td>12</td><td>DO</td><td>J1/2</td><td></td></tr>
<tr><td>13</td><td>CLK</td><td>J2/3</td><td></td></tr>
<tr><td>VCC</td><td>3V</td><td>J2/1</td><td></td></tr>
<tr><td>RST</td><td></td><td>J2/2</td><td></td></tr>
<tr><td>GND</td><td>GND</td><td>J2/9</td><td></td></tr>
</tbody>
</table>