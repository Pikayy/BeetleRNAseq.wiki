Quality control using Fastqc can be found here.

https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-control

**Bash file title**

    #!/bin/bash

    #SBATCH -A b2013028
    #SBATCH -p core
    #SBATCH -n 2
    #SBATCH -t 20:00:00
    #SBATCH --mail-user=xuyue.yang@su.se
    #SBATCH --mail-type=ALL