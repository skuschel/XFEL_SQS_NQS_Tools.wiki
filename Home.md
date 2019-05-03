Welcome to the XFELMay2019 wiki!

# Analysis notes
These notes are here to enable quick reproduction of analysis at XFEL. 
Please document import aspects of the analysis tools here. 
Be brief, but clear.

More detailed documentation is here:

https://docs.google.com/document/d/1-t6IVIgW5v4c1h8NEXOttyI2ro-rJ3YPysrXIUM2zxo/edit

# Logbook: 
Commissioning log book: 

in.xfel.eu/elog/SQS+Proposal+2430/ 

Moving runs to maxwell server:

https://in.xfel.eu/metadata/proposals

# Offline:  
## SSH Access:
The offline analysis is done on the DESY Maxwell servers. 
The Maxwell servers cannot be accessed from the terminals in the control room. 
They may be accessed from your laptop.

## Instructions for logging in and setting up enviroment:
```bash
ssh -Y USERNAME@bastion.desy.de
ssh -Y max-exfl  
module load exfel exfel_anaconda3
```

## Cloning data analysis git repository:
```bash
git clone /gpfs/exfel/exp/SQS/201921/p002430/usr/Software/kuschelware.git
```

This is a local repo that we’ll push to the online git repo at the end of the experiment.

## Jupyterhub access:
http://max-jhub.desy.de/

## Best practices for git repo:
As you add materials / analysis code, update the README.md with documentation for your script. 
Also add inline documentation for what your code is doing.

Once you are done with updates, execute the following commands:
```bash
git add NEWFILE
git commit -a -m “Message documenting changes”
git push
```

Once these changes are done. 
Your code will be available to everyone using the git repo.

To grab newest analysis, type ```git pull```

We are having issues with permission. 
In case of permissions issues, execute `chmod g+rws -R /.../GITDIRECTORY`

# Online:
## Access:
The online analysis is done from the terminals in the hutch.

## Instructions for logging in:
Open terminal
`ssh USERNAME@exflonc##`

Replace ## with: 36 for hutch, 30-35 when hutch has beam.

## Setting up data steam:
```bash
module load exfel exfel_anaconda3
karabo-bridge-serve-files -h PATH PORT
```

PATH points to H5 file
PORT some computer port greater than 1000

## Phillipe stuff (Needs better documentation):
Copy his stuff
```bash
Module load exfel exfel_anaconda3
./setup.py
./start.py
```
In theory, this can run online analysis for us, but we were unable to start the software using our unix accounts. Hopefully, a happy marriage between our code and his can happen when he returns next week.

## karabo-gui (Needs better documentation):
Useful thing for controls???
Shows pressures, experiment, change voltages, yada, yada

# Locations of experiment files (both online and offline)

Commissioning experiment: 
`/gpfs/exfel/exp/SQS/201921/p002430`

Methane cluster experiment: 
`/gpfs/exfel/exp/SQS/201802/p002176`

## Subdirectories:
`/raw` : contains H5 files

`/proc` : ?????

`/scratch` : scratch directory for intermittent files during processing

`/usr` : longer term storage for analysis files

# Useful references:
Karabo (python) 
https://karabo-data.readthedocs.io/en/latest/index.html
https://in.xfel.eu/readthedocs/docs/karabofai/en/latest/index.html#
https://in.xfel.eu/readthedocs/docs/karabo/en/latest/index.html
https://in.xfel.eu/readthedocs/docs/data-analysis-user-documentation/en/latest/karabo_bridge/py-client.html
https://karabo-data.readthedocs.io/en/latest/Demo.html
	
Cheetah http://www.desy.de/~barty/cheetah/Cheetah/EuXFEL_data_analysis.html
