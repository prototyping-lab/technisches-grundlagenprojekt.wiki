# 🧙‍♂️

### Was ist überhaupt ein Code?

Ein Code ist eine klare Vorschrift, die jedem Zeichen eines Zeichenvorrats einem anderen Zeichen eines anderen Zeichenvorrats zuordnet. Beispielsweise stellt der Morsecode eine klare Zuordnung zwischen Buchstaben und einer Abfolge kurzer und langer Signale her.




## Code-Arten
Je nach Verwendungszweck unterscheidet man zwischen verschiedenen Code-Arten wie den Numerischen-, Alphanumerischen- und den Leistungs-Codes.

* **Numerische Codes** wie der Binär- oder Barcode, codieren Ziffern. Angewendet werden sie in der IT-Brance oder in Warenhäusern in Form von Artikelnummern.

* **Alphanumerische Codes** sind dazu da, um Texte auf Computern speichern zu können. Computer verstehen nur Zahlen im Binärsystem. Zum Speichern von Text müssen also alle Zeichen (Buchstaben, Zahlen und Sonderzeichen) in Codes aus dem Binärsystem umgewandelt werden. Zum Beispiel entspricht der Bustabe D dem Binärcode 01000100. Zu den Alphanumerische Codes gehören  der ASCII-Code, ISO-Code, Unicode. Diese werden in den nachfolgenden Abschnitten näher beschrieben.

<img src ="https://i.ibb.co/7tNLWGT/keyboard3.png">

* **Leitungscodes** dienen zur Zuordnung von Binären Zahlenfolgen (1000011) zu beispielsweise Strömen, Spannungen oder Lichtintensitäten, die für die Informationsübertragung bei  Telekommunikation notwendig sind. Als Übertragungsmedien der Signale eignen sich dem entsprechend Kupferleitungen oder Lichtwellenleiter (Glasfaserkabel).




 ---
 
 
# Ascii Code

American Standard Code for Information Interchange kurz Ascii. Die Anfänge fand der ASCII-Code in der Telegrafie und dem Morse-Code. Dieser wurde 1963 von der American Standards Association herrausgebracht.
Der ASCII-Code enthält alle Groß- und Kleinbuchstaben, Zahlen, einige Sonderzeichen und Steuerzeichen (Zeichen, die nicht dargestellt werden, z.B. Zeilenumbruch).
 


Der ASCII-Code enthält insgesamt nur 128 Zeichen. Dies ist auch der Grund, warum europäische Umlaute wie Ä,Ö,Ü...  nicht enthalten sind. Jedes Zeichen ist im ASCII-Code 7 Bit groß. Die Rechnung ist 2<sup>7</sup>=128 




<table class="table table-striped">
<thead>
<tr>
<th><p>Schriftzeichen </p></th>
<th><p>Dezimal </p></th>
<th><p>Hexadezimal </p></th>
<th><p>Binär   </p></th>
</tr>
</thead>

<tbody>
<tr>
<td><p>A              </p></td>
<td><p>65      </p></td>
<td><p>41          </p></td>
<td><p>1000001 </p></td>
</tr>

<tr>
<td><p>B              </p></td>
<td><p>66      </p></td>
<td><p>42          </p></td>
<td><p>1000010 </p></td>
</tr>

<tr>
<td><p>C              </p></td>
<td><p>67      </p></td>
<td><p>43          </p></td>
<td><p>1000011 </p></td>
</tr>

</tbody>
</table>

*Ausschnitt einer Ascii Tabelle*

---

### ISO 8859

Isocode (ISO = International Organisation for Standartization) baut auf ASCII auf, aber besitzt nicht nur 7 Bits, sondern 8 Bits / 1 Byte. Dadurch gibt es doppelt soviele Kombinationsmöglichkeiten wie beim ASCII-Code 2<sup>8</sup>=256  .

Die ersten 127 Zeichen von ISO 8859 stimmen mit ASCII überein. Die übrigen Zeichen bilden Umlaute aus anderen Sprachen ab. Beispielsweise enthält ISO 8859-1 viele europäische Umlaute, wie z.Bsp.  Ä, Ö und Ü aus dem Deutschen Alphabet.

Es gibt für verschieden Sprachen, verschieden IsoCode's. 
So steht der Iso-Code 8859-1 für Latin-1, Westeuropäisch.
Der Code 8859-8	steht für Hebräisch

<table class="float-right wikitable">
<caption><a title="ISO 8859">ISO 8859</a>
</caption>
<tbody><tr>
<th><a class="mw-selflink selflink">-1</a>
</th>
<td><i>Latin-1</i>, Westeuropäisch
</td></tr>
<tr>
<th><a title="ISO 8859-2">-2</a>
</th>
<td><i>Latin-2</i>, Mitteleuropäisch
</td></tr>
<tr>
<th><a title="ISO 8859-3">-3</a>
</th>
<td><i>Latin-3</i>, Südeuropäisch
</td></tr>
<tr>
<th><a title="ISO 8859-4">-4</a>
</th>
<td><i>Latin-4</i>, Nordeuropäisch
</td></tr>
<tr>
<th><a title="ISO 8859-5">-5</a>
</th>
<td>Kyrillisch
</td></tr>
<tr>
<th><a title="ISO 8859-6">-6</a>
</th>
<td>Arabisch
</td></tr>
<tr>
<th><a title="ISO 8859-7">-7</a>
</th>
<td>Griechisch
</td></tr>
<tr>
<th><a title="ISO 8859-8">-8</a>
</th>
<td>Hebräisch
</td></tr>
<tr>
<th><a title="ISO 8859-9">-9</a>
</th>
<td><i>Latin-5</i>, Türkisch
</td></tr>
<tr>
<th><a title="ISO 8859-10">-10</a>
</th>
<td><i>Latin-6</i>, Nordisch
</td></tr>
<tr>
<th><a title="ISO 8859-11">-11</a>
</th>
<td>Thai
</td></tr>
<tr>
<th><s>-12</s>
</th>
<td>(existiert nicht)
</td></tr>
<tr>
<th><a title="ISO 8859-13">-13</a>
</th>
<td><i>Latin-7</i>, Baltisch
</td></tr>
<tr>
<th><a title="ISO 8859-14">-14</a>
</th>
<td><i>Latin-8</i>, Keltisch
</td></tr>
<tr>
<th><a title="ISO 8859-15">-15</a>
</th>
<td><i>Latin-9</i>, Westeuropäisch
</td></tr>
<tr>
<th><a title="ISO 8859-16">-16</a>
</th>
<td><i>Latin-10</i>, Südosteuropäisch
</td></tr></tbody></table>


---

### Unicode
Auch Unicode baut auf ASCII auf. Im Moment (Version 13.1) enthält Unicode 143,859  Zeichen.
ASCII ist der Ursprung von Unicode. In der aktuellen Version 13.0 enthält Unicode 143,859 Zeichen und ist damit der umfangreichste Alphanumerische Code. Seine Vorteile liegen dadrin, dass dieser Code um Sprachen und Zeichen erweitert werden kann ohne diese in ein andern Code kodieren, wobei Kodierungsfehler entstehen könnten.

Das Ziel von Unicode ist es, alle Zeichen der Welt, aus allen Sprachen in einem Paket zusammenzuführen. Dies funktioniert nur, indem Unicode die inkompatiblen Kodierung zwischen den verschiedenen Ländern beseitigt.

Unter diesem [Link](http://string-functions.com/encodedecode.aspx), könnte ihr selber die Probleme von verschieden Codes ausprobieren. Umlaute werden anders dargestellt in verschieden Codes.

Zudem kommen auch die Emoji hinzu welche nicht nur in Standart Gelb, sondern in unterschiedlichen Farben verfügbar sind um gezielt gegen Rassismus und Ausgrenzung vorzugehen. So werden auch nach und nach z.Bsp. homosexuelle Paare, Frauen mit Bart oder Frauen mit Kopftüchern hinzugefügt.
# 🧕🏽

Emoji sind geprägt durch die Gesellschaft und lassen sich  von Generation zu Generation anders deuten.
So sind diese Emoji z. Bsp. **💩,🍌,🍆,😏** in der Generation Y  mit einer starken Doppeldeutigkeit belegt, welche die Generation X nicht versteht oder kennt. 



<img src="https://s3.eu-central-1.amazonaws.com/centaur-wp/econsultancy/prod/content/uploads/archive/images/0007/3078/oban_emoji1.png">



Die am häufisten benutzte Variante im Internet ist UTF-8.
Texte werden so kodiert, dass sie möglichst wenig Speicher verbrauchen. Daher haben die Zeichen unterschiedliche Längen. Das kürzeste Zeichen ist 8 Bit lang und das längeste 32 Bit.

*Unicode-Tabelle in Hexadezimalzahlen*
<table class="styled-table__StyledTable-sc-14rwhqu-0 cSrqSz"><tbody><tr class="styled-tr__StyledTr-brpiav-0 iArneM"><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">0 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">1 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">2 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">3 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">4 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">5 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">6 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">7 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">8 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">9 </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">A </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">B </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">C </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">D </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">E  </p></th><th class="styled-th__StyledTh-sc-1ygh9q4-0 STtiU"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">F </p></th></tr><tr class="styled-tr__StyledTr-brpiav-0 iArneM"><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">0030 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">0 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">1 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">2 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">3 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">4 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">5 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">6 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">7 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">8 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">9 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">: </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">; </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">&lt; </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">= </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">&gt; </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">? </p></td></tr><tr class="styled-tr__StyledTr-brpiav-0 iArneM"><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">0040 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">@ </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">A </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">B </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">C </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">D </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">E </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">F </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">G </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">H </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">I </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">J </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">K </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">L </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">M </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">N  </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">O </p></td></tr><tr class="styled-tr__StyledTr-brpiav-0 iArneM"><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">0050 </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">P </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">Q </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">R </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">S </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">T </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">U </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">V </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">W </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">X </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">Y </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">Z </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">[ </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">\ </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">] </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">^  </p></td><td class="styled-td__StyledTd-qxmz8k-0 fxVApJ"><p class="styled-p__StyledP-sc-1irow49-0 bgCsMQ">_ </p></td></tr></tbody></table>

# Quiz
[Teste dein Wissen](https://docs.google.com/forms/d/15anImUJ634tgLJ-RnMy08kSAJZpmVA5bnNzcTGH4sPg/edit?no_redirect=true)