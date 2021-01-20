<html><head></head><body>


<h1>Installation Instructions</h1>

<p> For compilation, a FORTRAN compiler, and BLAS and LAPACK libraries are required.
To install the code, specify the compiler, the relevant compiler specific options and 
the path to BLAS and LAPACK libraries in the file 'makefile.include' present in the src 
directory. The relevant options for the GNU and Intel FORTRAN compilers are provided in 
the 'arch' subdirectory. </p>
<p>Once the 'makefile.include' is prepared, type 'make'.This should compile the ej_calc 
and suscep codes and place the generated executables (ej_calc_form, ej_calc_spin, suscep) 
in the 'bin' directory outside the 'src' directory.</p>

<p></p>




    
</body></html>