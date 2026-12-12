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

## launch the Apptainer

(I put this command in a file called apptainer.sh so I don't have to retype all the time.)

FIXME> put a version of apptainer.sh into the learners/files folder and test link prompts a download.

Start the Apptainer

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
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell --shell=/bin/bash -B /cvmfs,/exp,/nashome,/pnfs/dune,/opt,/run/user,/etc/hostname,/etc/hosts,/etc/krb5.conf --ipc --pid /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest```

:::::::::::::::::::::::::::::

:::::::::::::::::::: solution

## CERN apptainer

``bash
/cvmfs/oasis.opensciencegrid.org/mis/apptainer/current/bin/apptainer shell --shell=/bin/bash -B /cvmfs,/afs,/opt,/run/user,/etc/hostname --ipc --pid /cvmfs/singularity.opensciencegrid.org/fermilab/fnal-dev-sl7:latest
```

::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::


## then do the following to set up DUNE code

you can store this as `mysl7.sh` and run it every time you log in.  

FIXME> reusable sl7_setup_2025.md repair
<!--{% include sl7_setup_2025.md %}-->

## then do the following to get authentication to remote data and batch systems

If you want to do data access or submit batch jobs, you also need to do some authentication

FIXME> reusable sl7_token.md repair
<!--{% include sl7_token.md %}-->

