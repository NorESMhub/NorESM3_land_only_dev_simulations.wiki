
1. **Checkout the most recent tag**

````
> git clone https://github.com/NorESMhub/NorESM.git <noresm-base>
> cd <noresm-base>
> git tag --list
> git checkout noresm2_5_alphaxx
````

2. **Create a new case,** e.g 
````
./create_newcase --case n1850.FATES-SP.ne30_tn14.alpha08d.20241209 --compset 1850_DATM%QIA_CLM60%FATES-SP_SICE_SOCN_MOSART_SGLC_SWAV --res ne30pg3_tn14 --project nnXXXXk --run-unsupported --mach betzy --compiler intel-oneapi

````

3. **Changes in the env_*.xml files** should be done with `./xmlchange`, e.g.
````
./xmlchange NTASKS=1920
./xmlchange NTASKS_OCN=256
./xmlchange ROOTPE=0
./xmlchange STOP_OPTION=nyears
./xmlchange STOP_N=7
./xmlchange REST_N=1
./xmlchange REST_OPTION=nyears
./xmlchange RESUBMIT=3
./xmlchange --subgroup case.run JOB_WALLCLOCK_TIME=48:00:00
./xmlchange --subgroup case.st_archive JOB_WALLCLOCK_TIME=03:00:00
````
4. **Run case on Betzy**
./case.setup
./case.build
./case.submit

5. **Store the history files on NIRD**  
Use the rsync command to move the archive folder. (replace 'rosief' with your username of course) e.g.: 
````
rsync -aP --chown=OWNER:GROUP <path_to_output> rosief@login.nird.sigma2.no:/datalake/NS9560K/noresm3/cases/
````
Obviously change 'rosief' to your own username... 

6. **Run land diagnostics**
````
git clone https://github.com/NorESMhub/xesmf_clm_fates_diagnostic
cd xesmf_clm_fates_diagnostic/scripts
 . setup.sh 
python run_diagnostic_full_from_terminal.py /datalake/NS9560K/noresm3/cases/**case**/lnd/hist/ pamfile=fates-sp_pams.json outpath=/datalake/NS9560K/www/diagnostics/noresm/**username/**
````
7. **Put diagnostics output somewhere you can see it**
Using 
outpath=/datalake/NS9560K/www/diagnostics/noresm/**username/**
will make the diagnostics appear at e.g. 

https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/rosief/

8. **Push your case to github** 
(this is not yet set up for land only simulations)
* Determine what branch your experiment **case directory** will live on (this is not related to the alphaXX tag you used to create your case). Current supported branches are:
       * noresm25_preindust_coupled
       * noresm25_preindust_amip

* Determine a case name for your run using the proposed naming convention of compset_alias.grid_alias.codeversion.somekindofinfo.yyyyymmdd (How is this different from the case name we alraty made with the alpha tag - I'm confused!)
* Open an issue and fill out the template -- include a link to the branch in the issue (when pushed)

* Create your case directory and using the script (where is this script) push your case directory to the branch