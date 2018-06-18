You need to modify your configuaration file VisCapCancer.cfg with the help of the following:

> panel.of.normals :  # This is the directory where all the normal depth of coverage files are.

> custom_gridlines_file # The path for the cytoband file. Can be downloaded from ucsc web broswer.

> interval_list_dir # this is a directory where the interval file(bed file) is in.

> interval_file_pattern # the file name of the interval file

> interval_list_coord_adjust # you do not need to change this unless under specific circumstances.

> cov_file_pattern # the extension in depth of coverage files that are used.

> cov_field  # The column that is read from the coverage files. Do not change if using gatk depth of coverage 

Generally you do not need to change the rest of the config file unless under specific conditions. The rest of the parameters are set to optimize the results.