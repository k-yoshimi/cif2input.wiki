```
usage: cif2input.py [-h] -i [CIF_FILE] -pp [PSEUDO_PATH] [-k [DK_PATH]]
                    [-qg [DQ_GRID]] [-pk [PSEUDO_KIND]] [-q [QUEUE]] [-r]

make input files for QE from a cif file.

optional arguments:
　-h, --help            show this help message and exit
  -i [CIF_FILE], --input_cif [CIF_FILE]
                        cif file (default: )
  -pp [PSEUDO_PATH], --pseudo_path [PSEUDO_PATH]
                        Path to psuedo potentials (default: )
  -k [DK_PATH], --dk_path [DK_PATH]
                        Path to input data. (default: 0.1)
  -qg [DQ_GRID], --dq_grid [DQ_GRID]
  -pk [PSEUDO_KIND], --pseudo_kind [PSEUDO_KIND]
  -q [QUEUE], --queue [QUEUE]
  -r, --rel
```

Essential options: ``-i`` and ``-pg`` 