
<!DOCTYPE html>
<html>
<head>
<style>
  h1 {color:black;}
  p {color:black;}
  #p1 {color:blue;}
</style>
</head>
<body>

<h2>Tutorial to run EMVORADO-Pol Forward Operator (FO)
<br>Log: P. Shrestha
<br>24-06-2021
</h2>
-----------------------------------------------------------------
<h3>Login to Cluma2
</h3>
<p id="p1">Now you are in root directory
<br>m02/../../</p>

-----------------------------------------------------------------
<br>echo $SHELL
<p id="p1">if output == /bin/tcsh then</p>
<br>vi .cshrc
<p id="p1">Add following at end of file:</p>
<br>#PATH
<br>setenv PATH ./:${PATH}
<p id="p1">and save</p>
<br>source .cshrc
<br>
-----------------------------------------------------------------

<h3>Copy EMVORADO CODE to your root directory</h3>
<br>cp -rf /../../../shared-data/emvorado-offline .
<p id="p1">IMPORTANT ** NEED PERMISSION FROM DWD TO ACCESS THE SOURCE CODE ** </p>

-----------------------------------------------------------------
<h3>Compile the code</h3>
<br>cd emvorado-offline
<br>cd build_cluma2
<br>./make_rcl_x86-gnu.sh
<p id="p1">Once complete, it should create a executable</p>
<br>ls *.exe
<p id="p1">output should show cosmo_refl_offline_master_par_rcl-x86-gnu.exe</p>
-----------------------------------------------------------------

<h3>Run the code </h3>
<br>cd ..
<br>cd run_cluma2
<br>ls
<p id="p1">/input folder contains text file with time stamp (ddhhmmss) in UTC.
/lookuptables contains binary files for different hydrometeors
these files are created at runtime if the folder is empty, else it will
read these files. The values are dependent on the hydrometeor types used
in the code. Care should be taken to note that the model run and forward
operator run use the same hydrometeor types
</p>
<p id="p1">run_emovorad_pol_cluma2.sh is a shell script which generates the namelist
for FO runs, including the PBS script for job submission.
</p>
<p id="p1">job_submission.ksh executes the above script for runtime and updates the
run_emovorad_pol_cluma2.sh variables.
<br>Users should check both scripts</p>
<p id="p1">Now, run the FO</p>
<br>./job_submission.ksh
<br>ls -ltr
<p id="p1">A new run directory is created
<br>Check if the job is running</p>
<br>qstat
<br>
<p id="p1"> The first run might take 3.5 hours just to generate the lookup table.
Once, this run is complete, change do_lut='false' in job_submission.ksh and re-run.
This will be now much faster run. </p>
<br>./job_submission.ksh
-----------------------------------------------------------------
<p id="p1">Enter the run directory</p>
<br>cd BoxPol*
<br>ls
<p id="p1">It has multiple directories, but of interest are - emvo_runs and emvo_output.
<br>/emvo_runs is the folder where the FO is executed.
<br>/emvo_output is the directory where FO outputs are generated.</p>
<br>cd emvo_runs
<br>ls
<br>cd run_01115500
<p id="p1">This is an eg., the run directory name will change based on
different time stamps used. </p>
<br>ls
<p id="p1">INPUT_DBZSIM and INPUT_RADARSIM are the namelist for FO,
log_file and err_file are model logs while the FO is running.
YUTIMING is generated when the model run is complete.
</p>
-----------------------------------------------------------------
<p id="p1">Check the FO output</p>
<br>cd ../../emvo_output
<br>ls
-----------------------------------------------------------------
</body>
</html>