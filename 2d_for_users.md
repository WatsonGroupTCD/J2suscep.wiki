<html><head></head><body>
<h1>For Users</h1>

<h2>Code execution</h2>

<p>The execution of the code (for an input files named file1 and file2) is done in either of the following way:</p>
<pre>suscep file1 file2</pre>
<p> or </p>
<pre>j2suscep -S file1 file2</pre>
<p>The details of the format for the input file are given below:</p>


<br>
<h2>Format of Input File1</h2>
<p>The format of this file is identical to File1 for ej_calc and is described below:</p>

<pre>
magnetic centres
&lt;number of paramagnetic centres&gt;
No. of J values
&lt;number of j-value>
Hamiltonian
&lt;First interaction associated with the first j-value&gt;
&lt;Second interaction associated with the first j-value&gt;
&lt;Third interaction associated with the first j-value&gt;
And so on
****
&lt;First interaction associated with the second j-value&gt;
&lt;Second interaction associated with the second j-value&gt;
&lt;Third interaction associated with the first j-value&gt;
And so on
****
&lt;First interaction associated with the third j-value&gt;
&lt;Second interaction associated with the third j-value&gt;
&lt;Third interaction associated with the first j-value&gt;
And so on
Hamiltonian Ends
</pre>

<p>The first line has to state 'magnetic centres' and the second line will specify how many magnetic centres are there. 
Then the number of J-values are specified. After that the Hamiltonian is specified.</p>
<p>The spin interactions under a single J-value are specified in a single block. 
The spin interactions for different J-values are separated by '****'. The line 'Hamiltonian Ends' is needed in the end and is not preceded by '****'.</p>
<p><b>Note:</b> The terms ‘magnetic centres’, ‘No. of J values’, ‘Hamiltonian’ and ‘Hamiltonian Ends’ are case-sensitive.</p>




<h2>Format of Input File2</h2>
<p>File2 contains the additional information required to calculate the temperature dependence of magnetic susceptibility and the format is as follows:</p>

<pre>
spin
&lt;spin on the first paramagnetic centre&gt;
&lt;spin on the second paramagnetic centre&gt;
&lt;spin on the third paramagnetic centre&gt;
And so on
J-values
&lt;1st J-value (in cm-1)&gt;
&lt;2nd J-value (in cm-1)&gt;
&lt;3rd J-value (in cm-1)&gt;
And so on
g value
&lt;g value&gt;
Field Strength
&lt;Field Strength (in Oersted)&gt;
Temperature range
&lt;Minimum temperature (in Kelvin)&gt;
&lt;Maximum temperature (in Kelvin)&gt;
Step size
&lt;Interval for temperature increments&gt;
</pre>


<p>This is the format of File2. The first line has to state 'spin' and then the spin (number of unpaired electrons/2) on each paramagnetic centre is specified. The line 
containing ‘J values’ is followed by the strength of each J-value (in cm<sup>-1</sup>) specified on separate lines. This is followed 
by the definition of the g value which is then followed by the filed strength (in Oersted) and temperature (in Kelvin). The final term is the step size for temperature (in Kelvin).</p>

<p><b>Note:</b> The terms ‘magnetic centres’, ‘spin’, ‘No. of J values’, ‘J-values’, ‘g value’, ‘Hamiltonian’, ‘Field Strength’, 'Temperature range' and 'Step size' are case-sensitive.</p>


<p></p>




    
</body></html>
