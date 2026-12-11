---
title: "Testing-markdown"
---
<!--output: html_document-->

:::::::::::: keypoints

- This is a sandbox

:::::::::::::::::::::

**Step B. Insert it into a parent episode**

Here we are hoping to print the contents of testing-inclusion.Rmd

Both that and this file are in the instructors directory.

Note it appears that testing-inclusion.Rmd does not need to be listed in config.yaml 

<!--{r, child="testing-inclusion.Rmd"}-->


That works?


``` r
print("hello world!")
```

``` output
[1] "hello world!"
```


``` output
[1] "December 11, 2026 at 14:34:56 UTC"
```
Testing inline printing 

This report was generated at 02:34:56 PM local time.

[R Markdown Cookbook](https://pkg.yihui.org/rmarkdown-cookbook/update-date)

For Windows users, see the 
[Windows Setup instructions](Windows.md)

From this file which is in instructors, reference learners/Windows.md as [Windows Setup](../learners/Windows.md)

[Linking from within the instructors directory to guide.md](guide.md)

Visit the [new yorks times science section on tuesdays][nytimes]

[nytimes]: https://nytimes.com

