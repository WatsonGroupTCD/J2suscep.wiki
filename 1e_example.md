<html><head></head><body>
<h1>Example Input Files</h1>

<h2>Example 1</h2>
<h3>Example Input File for "File 1"</h3>
<p>To understand the construction of the input files, let us take the example of a dimeric Mn complex shown in Figure 1 below.
<font face="Arial, Helvetica, sans-serif" size="-2">[<a href="refs.htm#Libby" class="showTip Libby">Libby</a>]</font></p>

<p align="center"><img src="img/mn2.jpg" alt="Mn2 structure"><br /><b><i>Structure of the {Mn<sup>IV</sup><sub>2</sub>} complex. Colour scheme: Mn (dark blue), C (black), 
N (blue) and O (red). Hydrogen atoms have been removed for clarity.</i></b></p> 
<p>The Mn centres in this complex interact with each other via the oxo groups and the Hamiltonian for this complex can written as follows:</p>
<center> <font face="Courier New, Courier, monospace" size="-2">&nbsp;&nbsp;&nbsp;&nbsp;</font>H&#770 = -2J&lt;s<sub>1</sub>.s<sub>2</sub>&gt; </center>

<p>This Hamiltonian can be represented using the following input file: </p>
<pre>
magnetic centres
2
J values
1
Hamiltonian
1 2
Hamiltonian Ends

</pre>



<h3>Example Input File for "File 2"</h3>
<p>The following is an example spin operator file for the same {Mn<sub>2</sub>} system. The spin operators were obtained using Bader population analysis and the 
energy was obtained from DFT calculations. The DFT calculations were performed using the PBE0 functional in conjunction with the SDDALL basis set 
having an effective core potential for the Mn atoms and 6-31g (d,p) basis set for C, O, N and H atoms. The first two numbers on each line represent the 
spin density on each of the two Mn centre in a given spin configuration and the last number on the line represents the energy of the corresponding state in Hartrees. </p>
<pre>
2.8580703 -2.8580187 -2.102258638432228E+03
2.9222485 2.9222495 -2.102255438348413E+03
</pre>

<p>The energies are given here in scientific notation but they can be in non-scientific notation too.</p>
<p>These example input files and the resultant output file have also been provided as separate files in the package in the 'examples'directory.</p>
<br>





<h2>Example Input File for "File 1".inp </h2>
<p>To understand the construction of the input files, let us take the example of a {Mn<sub>6</sub>} coordination complex shown in the figure below.
<font face="Arial, Helvetica, sans-serif" size="-2">[<a href="refs#Tandon" class="showTip Tandon">Tandon</a>]</font>  </p>

<p align="center"><img src="img/mn6.jpg" alt="Mn6 structure"><br /><b><i>Structure of the {Mn<sub>6</sub>} complex. Colour scheme: Mn (dark blue), P (pink), Cl (green), C (black), 
N (blue) and O (red). Hydrogen atoms have been removed for clarity.</i></b></p>
 
<p>The Mn centres in this complex interact with each other via the phosphonate ligands and the central Cl<sup>-</sup> ion. 
Each Mn centre in this complex has 1 trans- and 4 cis- neighbours and one requires 2 J-values to account for these cis- and trans- interactions between Mn centres.<font face="Arial, Helvetica, sans-serif" size="-2">[<a href="refs#Tandon" class="showTip Tandon">Tandon</a>]</font>   
Therefore, the Hamiltonian for this complex can written as follows:</p>
<center> <font face="Courier New, Courier, monospace" size="-2">&nbsp;&nbsp;&nbsp;&nbsp;</font>H&#770 = -2J<sub>1</sub>[&lt;s<sub>1</sub>.s<sub>4</sub>&gt; + 	
&lt;s<sub>2</sub>.s<sub>5</sub>&gt; + &lt;s<sub>3</sub>.s<sub>6</sub>&gt;] -2J<sub>2</sub>[&lt;s<sub>1</sub>.s<sub>2</sub>&gt; + 	
&lt;s<sub>1</sub>.s<sub>3</sub>&gt; + &lt;s<sub>1</sub>.s<sub>5</sub>&gt; + &lt;s<sub>1</sub>.s<sub>6</sub>&gt; + &lt;s<sub>2</sub>.s<sub>3</sub>&gt; + 
&lt;s<sub>2</sub>.s<sub>4</sub>&gt; + &lt;s<sub>2</sub>.s<sub>6</sub>&gt; + &lt;s<sub>3</sub>.s<sub>4</sub>&gt; + &lt;s<sub>3</sub>.s<sub>5</sub>&gt;
 + &lt;s<sub>4</sub>.s<sub>5</sub>&gt; + &lt;s<sub>4</sub>.s<sub>6</sub>&gt; + &lt;s<sub>5</sub>.s<sub>6</sub>&gt;] </center>
<br>

<p>This Hamiltonian can be represented using the following input file: </p>
<pre>
magnetic centres
6
J values
2
Hamiltonian
1 4
3 6
2 5
****
1 2
1 3
1 5
1 6
2 3
2 4
2 6
3 4
3 5
4 5
4 6
5 6
Hamiltonian Ends
</pre>
<br>



<h2>Example Input File for "File 2"</h2>

<p>The following is an example spin operator file for the above mentioned Mn<sub>6</sub> system. 
The spin operators were obtained using Bader population analysis and the energy was obtained from DFT calculations.<font face="Arial, Helvetica, sans-serif" size="-2">[<a href="refs#Tandon" class="showTip Tandon">Tandon</a>]</font>   
The first six numbers on each line represent the spin density on each of the six Mn centre in a given spin configuration and the 
last number on the line represents the energy of the corresponding state in Hartrees.</p>

<pre>
-3.7863320 3.7861321 3.7863107 3.7868157 -3.7862305 -3.7862343 -8.605807229691483E+03
-3.7861476 3.7886816 3.7866279 3.7867024 3.7888073 -3.7859959 -8.605807007350464E+03
-3.7885975 3.7885472 3.7866686 -3.7885253 3.7885196 -3.7865706 -8.605806946257479E+03
-3.7883188 3.7884830 3.7887427 -3.7882102 3.7889254 3.7890060 -8.605806714840277E+03
-3.7861387 3.7889810 3.7892562 3.7871543 3.7892340 3.7891449 -8.605806609885272E+03
3.7890715 3.7894288 3.7894591 3.7895166 3.7895544 3.7891216 -8.605806049221312E+03
</pre>
<br>
<p> The energies are given here in scientific notation but they can be in non-scientific notation too.</p>
<p>These example input files and the resultant output file have also been provided as separate files in the package along with other examples.</p>
<br>



<p></p>




    
</body></html>
