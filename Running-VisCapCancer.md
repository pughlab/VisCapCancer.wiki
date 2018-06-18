To run the code you can use linux command line.
After organizing the input directories(depth of coverage files for tumour and normal), interval file and, output directory you can use the following command to run VisCapCancer.

```
 Rscript VisCapCancer.R VisCapConfig.cfg  /path/to/depthofcoverage/tumour  /path/to/outputdir

```
Example:
```
 Rscript VisCapCancer.R VisCapCancer_NBL.cfg \
/users/pughlab/projects/NBL/DepthOfCoverage_tumour/output \
/users/pughlab/projects/NBL/output_somatic
```