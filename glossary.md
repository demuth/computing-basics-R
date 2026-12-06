---
title: Carpentries Workbench Glossary
---

# Carpentries Workbench Glossary

This glossary introduces the essential terminology used by the Carpentries Workbench. It is intended for instructors and lesson developers who are new to the Workbench, particularly those transitioning from the older Carpentries Styles template.

## 1. Workbench Fundamentals

**Carpentries Workbench**

The modern system used to create, maintain, build, and publish Carpentries lessons. It uses R, Pandoc, and a collection of R packages to transform Markdown source files into instructional websites.

**Sandpaper**

The primary R package responsible for building Carpentries lessons. It processes lesson files, manages the lesson structure, and generates the website.

**Pegboard**

An R package used by the Workbench to manage lesson structure, including episode organization, navigation, and instructional content.

**R**

The programming language used by the Workbench infrastructure. Instructors do not need to be experienced R programmers to create lessons, but they should become familiar with using RStudio and executing basic R commands.

**RStudio**

An integrated development environment (IDE) that provides an interface for editing lesson files, running R commands, building lessons, and previewing websites.

**Pandoc**

A document conversion system used by the Workbench to convert Markdown and other source formats into HTML and other publishing formats.

**Markdown (.md)**

A lightweight text formatting language used to write lesson episodes, setup instructions, glossaries, and supplementary materials.

**R Markdown (.Rmd)**

An extension of Markdown that supports executable R code chunks. It is not required for ordinary Workbench lesson episodes.

## 2. Lesson Directory Structure

**Project Directory**

The main folder containing all lesson source files, configuration files, images, and other lesson resources.

**config.yaml**

The primary configuration file for a Workbench lesson. It defines lesson information such as the title, contributors, language, and other site configuration settings.

**episodes/**

The directory containing the primary instructional lesson episodes. These files normally follow a numbered naming convention to establish their teaching order.

**Episode**

An individual instructional lesson document, usually written in Markdown. Episodes contain the lesson's teaching material, examples, exercises, and discussion.

**learners/**

The directory containing supplementary documents intended for learners, including setup instructions, glossaries, and additional resources.

**instructors/**

The directory containing instructor-oriented resources, such as teaching notes, workshop guidance, and other instructional support materials.

**setup.md**

The learner setup document, generally located in the learners directory. It describes the software and other preparations learners need before starting the lesson.

**index.md**

The lesson's main introductory page. It provides the lesson overview, learning objectives, and other introductory information.

**figures/**

A directory used to store images, diagrams, and other visual resources associated with lesson content. Images can be referenced from Markdown files.

**Supporting Files**

Files that supplement lesson content, including images, datasets, example scripts, PDFs, and other downloadable resources.

## 3. Markdown and Lesson Formatting

**YAML Front Matter**

A short configuration section at the beginning of a Markdown document, enclosed by three dashes. It provides metadata such as the document title.

Example:

```yaml
---
title: Windows Setup Instructions
---
```

**Heading**

A section title in Markdown, created using one or more `#` symbols.

Example:

```markdown
# Introduction
## Installing Bash
### Testing the Installation
```

**Code Block**

A section of Markdown used to display computer commands or programming examples.

Example:

````markdown
```bash
pwd
ls -l
```
````

**Fenced Code Block**

A code block surrounded by three backticks. The language identifier, such as `bash`, `r`, or `python`, can be specified to enable syntax highlighting.

**Inline Code**

A short command, filename, or programming expression placed between single backticks.

Example: `sandpaper::build_lesson()`.

**Relative Link**

A link to another document or resource using its location relative to the current Markdown file.

Example, when two documents are in the same directory:

```markdown
[Windows Setup](Windows.md)
```

**Image Reference**

A Markdown instruction that inserts an image into a lesson document.

Example:

```markdown
![Example terminal window](fig/bash-terminal.png)
```

The actual image path must reflect the location of the image relative to the Markdown document.

## 4. Building and Previewing Lessons

**Build**

The process of converting lesson source files into a functioning website.

**Build Cache**

Temporary information retained by the build system to speed up subsequent website builds.

**Rebuild**

A complete rebuild of the lesson website, rather than relying on previously generated files or cached information.

**site/**

The directory containing generated website files and intermediate build products. It is not the primary location for editing lesson content.

**site/docs/**

The generated website files, including HTML pages and associated web resources.

**site/built/**

Intermediate build products generated during lesson processing.

**Serve**

The process of starting a local web server so instructors can view their lesson website in a browser before publishing it.

**Live Preview**

A browser-based view of the locally generated lesson website. It allows instructors to inspect changes during lesson development.

**sandpaper::serve()**

An R command that starts the local lesson preview server.

**sandpaper::build_lesson()**

An R command that builds the lesson website.

**sandpaper::check_lesson()**

An R command that checks a lesson for structural and configuration problems.

**sandpaper::reset_site()**

An R command that removes generated site files and build information so the lesson can be rebuilt cleanly.

## 5. Git and GitHub

**Git**

A version control system that records changes to lesson files and allows instructors to track revisions.

**GitHub**

An online platform for storing Git repositories, collaborating on lesson development, and publishing lesson websites.

**Repository (Repo)**

A collection of lesson source files and their associated version history, managed using Git.

**Clone**

Creating a local copy of an existing GitHub repository on your computer.

**Commit**

Recording a set of changes to files in a Git repository.

**Push**

Sending locally committed changes to a remote repository, such as GitHub.

**Pull**

Retrieving changes from a remote repository and incorporating them into the local repository.

**Branch**

An independent line of development within a Git repository.

**main**

The primary branch containing the lesson's source files.

**gh-pages**

A Git branch traditionally used by GitHub Pages to publish a website.

**GitHub Pages**

A GitHub service that hosts static websites directly from repository content or configured publishing workflows.

**GitHub Actions**

GitHub's automation system. Workbench lessons can use automated workflows to build and publish lesson websites when source changes are pushed to GitHub.

**Pull Request (PR)**

A request to incorporate changes from one branch into another. Pull requests support collaboration, review, and quality control.

## 6. Old Styles Template versus Workbench

| Older Styles terminology | Workbench terminology or equivalent |
|---|---|
| `_episodes/` | `episodes/` |
| `_extras/` | `learners/` and `instructors/` |
| `_includes/` | Workbench-specific structure and Markdown resources |
| `_config.yml` | `config.yaml` |
| Jekyll | Sandpaper and Pandoc |
| Liquid variables | Pandoc/Workbench link and configuration mechanisms |
| Ruby-based build | R-based build |
| Jekyll website generation | Sandpaper website generation |
| `make serve` | `sandpaper::serve()` |
| Generated HTML | `site/docs/` |

The Workbench is more than a replacement for the old Styles template. It provides a different development and publishing workflow, with R and Pandoc handling much of the website generation.

## 7. Additional Useful Terms

**Accessibility**

The practice of making lesson materials usable by people with different abilities, including appropriate image descriptions, readable formatting, and accessible instructional content.

**Learning Objectives**

Statements describing what learners should be able to accomplish after completing a lesson.

**Prerequisites**

Knowledge or skills learners should have before beginning a lesson.

**Instructor Notes**

Additional guidance intended to help instructors teach a lesson effectively.

**Lesson Maintainer**

A person responsible for keeping lesson materials accurate, current, and functional.

**Static Website**

A website consisting of pre-generated files, such as HTML, CSS, JavaScript, and images, rather than pages dynamically generated by a server.

**Deployment**

The process of publishing a successfully built lesson website to its hosting location.

**Continuous Integration (CI)**

Automated processes that test or build a lesson when changes are submitted to a repository.

---

## 8. Essential RStudio Commands for Instructors

These are useful commands to keep available while developing a lesson.

| Command | Purpose |
|---|---|
| `getwd()` | Display the current working directory |
| `setwd()` | Change the working directory |
| `sandpaper::check_lesson()` | Check lesson structure and configuration |
| `sandpaper::build_lesson()` | Build the lesson website |
| `sandpaper::build_lesson(rebuild = TRUE)` | Force a complete rebuild |
| `sandpaper::reset_site()` | Clear generated site files and caches |
| `sandpaper::serve()` | Start the local preview server |

**A useful starting point:** Instructors new to the Workbench should become comfortable with the project directory, `config.yaml`, Markdown episodes, relative links, the `sandpaper::serve()` command, and GitHub publishing. These concepts provide the foundation for developing and maintaining a Workbench lesson.