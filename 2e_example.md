<html><head></head><body>
<h1>Example Input Files</h1>

<h2>Example Input File for "File 1"</h2>
<p>To understand the construction of the input files, let us take the example of a {Mn<sub>6</sub>} coordination complex shown in the figure below.
<font face="Arial, Helvetica, sans-serif" size="-2">[<a href="refs#Tandon" class="showTip Tandon">Tandon</a>]</font>  </p>

<p align="center"><img src="img/mn6.jpg" alt="Mn6 structure"><br /><b><i>Structure of the {Mn<sub>6</sub>} complex. Colour scheme: Mn (dark blue), P (pink), Cl (green), C (black), 
N (blue) and O (red). Hydrogen atoms have been removed for clarity.</i></b></p>
 
<p>The Mn centres in this complex interact with each other via the phosphonate ligands and the central Cl<sup>-</sup> ion. 
Each Mn centre in this complex has 1 trans- and 4 cis- neighbours and one requires 2 J-values to account for these cis- and trans- interactions between Mn centres.<font face="Arial, Helvetica, sans-serif" size="-2">[<a href="refs#Tandon" class="showTip Tandon">Tandon</a>]</font>   </p>
<p>The Hamiltonian for this complex can written as follows:</p>
<center> <font face="Courier New, Courier, monospace" size="-2">&nbsp;&nbsp;&nbsp;&nbsp;</font>H&#770 = -2J<sub>1</sub>[&lt;s<sub>1</sub>.s<sub>4</sub>&gt; + 	
&lt;s<sub>2</sub>.s<sub>5</sub>&gt; + &lt;s<sub>3</sub>.s<sub>6</sub>&gt;] -2J<sub>2</sub>[&lt;s<sub>1</sub>.s<sub>2</sub>&gt; + 	
&lt;s<sub>1</sub>.s<sub>3</sub>&gt; + &lt;s<sub>1</sub>.s<sub>5</sub>&gt; + &lt;s<sub>1</sub>.s<sub>6</sub>&gt; + &lt;s<sub>2</sub>.s<sub>3</sub>&gt; + 
&lt;s<sub>2</sub>.s<sub>4</sub>&gt; + &lt;s<sub>2</sub>.s<sub>6</sub>&gt; + &lt;s<sub>3</sub>.s<sub>4</sub>&gt; + &lt;s<sub>3</sub>.s<sub>5</sub>&gt;
 + &lt;s<sub>4</sub>.s<sub>5</sub>&gt; + &lt;s<sub>4</sub>.s<sub>6</sub>&gt; + &lt;s<sub>5</sub>.s<sub>6</sub>&gt;] </center>
<br>

<p>The input file using the Hamiltonian mentioned above can be prepared as described below. The following additional parameters are used to complete the file
 – J1: -3.48 cm-1, J2: -1.28 cm-1, g-value: 1.997, field strength: 1000 oersted. </p>
<pre>
magnetic centres
6
spin
2.0
2.0
2.0
2.0
2.0
2.0
No. of J values
2
J values
-3.48
-1.28
g value
1.997
Hamiltonian
j1(14 + 25 + 36) + j2(12 + 13 + 15 + 16 + 23 + 24 + 26 + 34 + 35 + 45 + 46 + 56)
Field Strength
1000.0
</pre>
<br>


<p>Here the number 6 in the second line specifies that there are 6 magnetic centres. This is followed by the specification of 
the spin on each centre. In this example, each centre has 4 unpaired electrons and hence a spin value of 2. It is necessary to 
specify this value up to the first decimal place even if the spin value is a whole number. After specifying the spin on each centre, 
the details about the Hamiltonian are provided. In this example, 2 J-values are required and the magnitude of each J-value (-3.48 
and -1.28 cm<sup>-1</sup> respectively) is described following the number of J-values. This is followed by the specification of the g-value 
and the Hamiltonian which is then followed by the magnitude of the field strength in Oersted units (1000.0 in this case).</p>
<p>This example input file and the resultant output file have also been provided as separate files in the package. </p>


<p></p>




    
</body></html>
