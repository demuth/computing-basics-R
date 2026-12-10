---
title: 2026 Speedrun of SL7 setup and test
teaching: 5
exercises: 0
---
<!-- permalink: sl7_speedrun-->

:::::::::::::::::; keypoints

- all in one place

::::::::::::::::::::::::::::

## Start the Apptainer


FIXME> challenge solution block build needed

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

FIXME> sl7_setup2025 and sl7 token includes

{% include sl7_setup_2025.md %}
{% include sl7_token.md %}

## check root

```bash
{% include examplerootfile.md %}
.q
```

## check rucio

```bash
{% include examplefindfile.md %}
```



