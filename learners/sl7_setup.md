---
title: 'Example SL7 setup for a new session'
teaching: 5 
exercises: 5
---
<!--permalink: sl7_setup-->

::::::::::::::::::::::::: keypoints

- getting basic applications on SL7
- getting authentication set ip

::::::::::::::::::::::::::::::::::: 

## Launch the Apptainer

FIXME> Add apptainer.sh in the learners/files/ directory.

(I put this command in a file called apptainer.sh so I don't have to retype all the time.)

FIXME> put a version of apptainer.sh into the learners/files folder and test link prompts a download.

Start the Apptainer:

<!--
> ## Choose your apptainer
> 
> > ## gpvm apptainer
> > ~~~
> > {% include apptainer_gpvm.md %}
> > ~~~
> > {: .language-bash}
> {: .solution}
> > ## cern apptainer
> > ~~~
> > {% include apptainer_cern.md %}
> > ~~~
> > {: .language-bash}
> {: .solution}
{: .challenge}
-->

:::::::::::::::::::::::: challenge

### Choose your apptainer

::::::::::::::::::::: solution

## gpvm apptainer

```bash
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell --shell=/bin/bash -B /cvmfs,/exp,/nashome,/pnfs/dune,/opt,/run/user,/etc/hostname,/etc/hosts,/etc/krb5.conf --ipc --pid /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```

:::::::::::::::::::::::::::::


:::::::::::::::::::: solution

## CERN apptainer

```bash
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell --shell=/bin/bash -B /cvmfs,/afs,/opt,/run/user,/etc/hostname --ipc --pid /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```

::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::


## then do the following to set up DUNE code

you can store this as `mysl7.sh` and run it every time you log in.  

FIXME> reusable sl7_setup_2025.md include repair, here we paste conents instead:
<!--{% include sl7_setup_2025.md %}-->

* * * *

```bash
# use ups to find programs - this only works on SL7

source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh

# do some data access setup
export IFDH_CP_MAXRETRIES=0  # no retries
export METACAT_SERVER_URL=https://metacat.fnal.gov:9443/dune_meta_prod/app
export METACAT_AUTH_SERVER_URL=https://metacat.fnal.gov:8143/auth/dune

# access some disks
export DUNEDATA=/exp/dune/data/users/$USER
export DUNEAPP=/exp/dune/app/users/$USER
export PERSISTENT=/pnfs/dune/persistent/users/$USER
export SCRATCH=/pnfs/dune/scratch/users/$USER

# set up the full DUNE SW suite

export DUNELAR_VERSION=v10_22_00d01 # you want to update this
export DUNELAR_QUALIFIER=e26:prof # you want to update this

setup -B dunesw ${DUNELAR_VERSION} -q ${DUNELAR_QUALIFIER}
```
* * * *

## then do the following to get authentication to remote data and batch systems

If you want to do data access or submit batch jobs, you also need to do some authentication

FIXME> reusable sl7_token.md include repair, referring to link instead.
<!--{% include sl7_token.md %}-->

See instead [sl7 Tokens](sl7_token.md)


