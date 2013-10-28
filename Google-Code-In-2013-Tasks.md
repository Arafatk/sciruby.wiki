**Attention: Please provide as much detail as possible for tasks. Remember, these are secondary school students, and some may have limited programming experience. Tell them what they need to do to succeed, and where/whom they can ask for help.**

## Example Tasks Grouped by Category

A global description of tasks is given here. To zoom in on specifics go to the project page and check the issue list. An list of included projects with links to their tasks can be found at the bottom of this page.

### Code Tasks
* Get all YARV-compatible gems in the SciRuby umbrella project (especially Statsample, NMatrix, Distribution, Minimization, Integration, Plotrb, Rubyvis, PubliSci, etc.) working together. Right now, dependency conflicts exist, particularly surrounding NArray and Ruby/GSL. We have versions of both of these gems (gsl-nmatrix and narray-nmatrix) which work with NMatrix, but they need to be listed as dependencies in place of the old versions.
 * Switch the Distribution, Integration, and Minimization gems to work with `gsl-nmatrix` instead of `gsl` (YARV only). These must be done before Statsample can be changed over, as Statsample depends upon these. Each of the three counts as one task (**three tasks total**). John Woods and David MacMahon will mentor for these tasks.
 * Get Statsample working with NMatrix instead of NArray. This requires replacing the `gsl` requirements with `gsl-nmatrix`, and switching NArray references to NMatrix. John Woods and David MacMahon will mentor for this task.
* Cross-list all SciRuby gems as biogems, so they'll be listed on biogems.info. (Don't rename them with the `bio-` extension.) We need to work on the biogem code generator but also on the main site http://biogems.info to better integrate the two community. Raoul JP Bonnal and Pjotr Prins will mentor for this task.
* Fix [NMatrix issue #151](https://github.com/SciRuby/nmatrix/issues/151), by getting NMatrix to *start* compiling with the latest version of LLVM. This task actually involves no C or C++; there's a bug in `extconf.rb` which prevents it from finding the correct compiler version. NMatrix can't compile without certain C++0x and C++11 extensions, and so a more-recent-than-default compiler must be available. It works fine with G++ v4.7, but seems to have problems with LLVM. (This task does not mean NMatrix has to compile properly with the most recent version of LLVM. There may be separate issues that need to be resolved. Your task is only to make sure that the `extconf.rb` can find the correct compiler.)
* Create a PubliSci Writer for Plotrb. This would allow easy plotting for any of PubliSci's input formats, and any other data formatted with the [DataCube](http://www.w3.org/TR/vocab-data-cube/) RDF vocabulary. [CubeViz](http://aksw.org/Projects/CubeViz.html), another DataCube visualization tool, shows the potential for RDF based plotting, but is much more difficult to set up than Ruby and the SciRuby gems. See [PubliSci issue #6](https://github.com/SciRuby/publisci/issues/6) for more information.
* Other SciRuby/BioRuby software projects and gems have coding tasks too (such as for bio-table and bio-loggger). Check the issue trackers listed below.

### Documentation & Training
* Create a git repository template for an empty Ruby gem to supplement the instructions [listed below](https://github.com/SciRuby/sciruby/wiki/Google-Code-In-2013-Tasks#in-this-wiki). It should also follow the SciRuby gem inclusion draft guidelines.
* Clean up the C, C++, and Ruby function comments throughout NMatrix so they render in beautiful HTML when RDoc is run. Each source file is worth one task. John Woods, Colin Fuller, and Carlos Agarie can mentor for this task.
* NMatrix non-API method documentation.  Many of the methods throughout the C++ extensions for NMatrix lack clear documentation on parameters, what they return, and sometimes even what they do; this makes it harder for new contributors to jump in and start coding.  Pick a less than fully documented method, explore what it does, and add documentation clarifying what you've figured out.  NMatrix mentors can suggest simpler or more complicated methods, depending on how deep you want to dive into the code.
* Write instructions in this wiki for creating a simple Ruby gem with no C or Java extensions. John Woods, Colin Fuller, or Pjotr Prins can mentor for these tasks.
 * Dependent Task: Write instructions for creating a Ruby gem with a C or C++ extension. Use NMatrix as your model.
 * Dependent Task: Write instructions for creating a Ruby gem with a Java extension. Use Ruby-Band as your model.
* Create video instructions (kind of like a [Railscast](http://railscasts.com/)) on how to install NMatrix and its dependencies (e.g., ATLAS). The instructions have already been compiled [in the NMatrix wiki](http://github.com/SciRuby/nmatrix/wiki). You just need to try them out yourself and walk people through it on different systems. If you need access to a Linux machine or something similar, you can ask the mentors. Anna Belak can mentor for this task.
* Create a video tutorial on how to create a biogem/scigem, setting up the development environment, create the first scaffold, add extension like engine, database, tests. Commit new code and share it on GitHub, then release it on Rubygems.org
* Other SciRuby/BioRuby software projects and gems have documentation tasks too. Check the individual issue trackers listed below.

### Outreach & Research
* Find an answer to [this StackOverflow question about the `volatile` keyword in C++](http://stackoverflow.com/questions/19169694/when-is-it-necessary-to-declare-volatile-values-in-ruby-c-extensions). Colin Fuller will mentor for this question.
* Find an answer to [this StackOverflow question about Travis-CI and GCC versions](http://stackoverflow.com/questions/19055501/travis-ci-fails-on-symbol-lookup-error-works-fine-elsewhere). Colin Fuller will mentor for this question.
* Find an answer to [this StackOverflow question about rbenv and Ruby debugging symbols](http://stackoverflow.com/questions/16427462/how-do-i-get-rbenv-to-keep-debugging-symbols). John Woods will mentor for this question, which may require familiarity with GCC (C compiler).
* As a preliminary task, research Cucumber and other test frameworks. Add to [NMatrix issue #150](https://github.com/SciRuby/nmatrix/issues/150) information on best practices for standardizing our testing framework. Anyone can mentor for this task.
* Ensure all of the SciRuby gems meet the [proposed standards for inclusion in SciRuby](https://github.com/SciRuby/sciruby/wiki/Gem-and-Subproject-Checklist). Keep track of what needs to be changed. We will generate additional tasks based on the outcome of your research. John Woods and Pjotr Prins will mentor for this task.
* Find a simple algorithm for Cholesky decomposition on sparse matrices. You should use Google Scholar as your resource. The algorithm should not be a parallel algorithm. Ideally, it should be useful for linked-list matrices or Yale matrices (Yale is preferable), which are also known as CSR matrices. Anna Belak and Alex Emly can mentor for this task.

### Quality Assurance
* Development on most Ruby projects is test-driven. That is, people write specs describing how the code should behave; and then go back and write the code. We need someone to rewrite the NMatrix specs [as outlined in the NMatrix issue tracker](https://github.com/SciRuby/nmatrix/issues/150). Currently, they're organized by features (roughly on the basis of when we added features). Instead, they should be organized by `Object#method`. Mentors for these tasks are John Woods and Colin Fuller.
 * See the _research_ task above on researching Cucumber and other test frameworks prior to embarking on one of these tasks.
 * Each existing spec file rewritten counts as a single task (**13 files/tasks in total**).
* Find a bug in any SciRuby project and write a spec which demonstrates the bug. Send a pull request. The spec should be written [as outlined in NMatrix issue #150](https://github.com/SciRuby/nmatrix/issues/150), and according to the _research_ task mentioned above. The mentor for this task depends upon where you find the bug.
* [Enable RDF validation](https://github.com/SciRuby/publisci/issues/9) in PubliSci, and ensure that all test outputs are still valid. Report any validation errors to the gem's [issue tracker](https://github.com/SciRuby/publisci/issues)
* Stress tests for NMatrix code.  NMatrix has a lot of back-and-forth between ruby and C++ code, and this sometimes leads to subtle bugs (for example, bugs that only happen when garbage collection runs at a particular time) that aren't caught by the unit tests because they only show up on long-running or complex programs. Pick a functionality and write stress tests that perform that function many times, on huge matrices, etc. Try to break things in unusual ways. (Keep these separate from normal unit tests so that the long-running tests don't get run with every commit.)
* Other SciRuby/BioRuby software projects and gems have testing tasks too. Check the issue trackers listed below.

### User Interface
* Create a new gem called `plotrb-ui`, and using the Rubyvis-based `SciRuby::Plotter` module in the old SciRuby gem as a model, try to create a very simple GUI for Plotrb. Basically, when people edit a plotrb file, the plot should update. Believe it or not, this is a pretty simple task — most of the work is already done in Plotter. If you don't want to create the gem structure, talk to John Woods, and he'll do it for you or show you how.
* Write a Plotrb function and rake task / generator for quickly creating jsfiddles for plot code. Zuhao can help with this.
* Create a better looking and easier to use web interface for [PubliSci's server extension](https://github.com/wstrinz/publisci-server). Knowledge of Ruby isn't necessarily required for this, but familiarity with an html templating language such as erb or haml would be helpful.
* [Update our website](https://github.com/SciRuby/sciruby.com/tree/source) to include a Like button for our Facebook page. John Woods can help you with this, and you'll need to ask him for instructions on how to edit our website via github pull requests.
* Develop standard 'stylesheets' for people wanting to make pretty plots in Plotrb or Rubyvis. How thick should the lines be? What fonts look good (serif versus sans serif)? What about the rules (the axes and such)? What about stroke versus fill? This topic might also fall under the UI category, as we expect some coding will be required and you might be able to devise some shortcuts for Plotrb as well. It's divided into several individual tasks.
 * **Preparation:** Devise a simple Plotrb API for applying a stylesheet to plots. Research/design for this task is worth one point; implementation is another point. Zuhao will mentor for these tasks.
 * **Screen plots:** Devise a stylesheet for screen plots which can be applied with the API.
 * **Print plots:** Devise a stylesheet for print plots which can be applied with the API.

## Issue trackers which have tasks listed
These primarily contain tasks in the categories Code, Documentation, and Quality Assurance. While any issue is a valid task for code-in, mentors have -- as much as possible -- tried to mark issues by difficulty level (newbie, intermediate, experienced)

_Note: you may notice many of the projects here have the prefix `bio-`. This refers to [Biogems](http://www.biogems.info/) and does not mean they are exclusively biological packages._

* [NMatrix](http://github.com/SciRuby/nmatrix) Dense and sparse linear algebra library for the Ruby language, written in Ruby, C, and C++.
* [Plotrb (30+ tasks)](https://github.com/SciRuby/plotrb/issues?state=open) Visualization tool based on Vega and D3.
* [BioInterchange (3 tasks)](https://github.com/BioInterchange/BioInterchange/issues) Generates interchangeable RDF from non-RDF data sources.
* [biogems.info website (20 tasks)](https://github.com/pjotrp/biogems.info/issues?state=open) is a generated website that scapes information from rubygems.org, github etc. For one, we want to add functionality for SciRuby (see also http://biogems.info)
* [biogem code generator (11 tasks)](https://github.com/helios/bioruby-gem/issues?state=open) Biogem builds on jeweler to generate Ruby gems for bioinformatics 
* [BioRuby (16 tasks)](https://github.com/bioruby/bioruby/issues?state=open) BioRuby project
* [bio-table (18 tasks)](https://github.com/pjotrp/bioruby-table/issues?state=open): Swiss army knife of tabulated data; transforming/filtering tab/csv
* [bio-logger (2 tasks)](https://github.com/pjotrp/bioruby-logger-plugin/issues?state=open): Bio-logger uses monkey-patching to add heaps of functionality to log4r
* [Bio-Sequenceserver (37 issues)](https://github.com/yannickwurm/sequenceserver/issues) Webserver for BLAST
* [bio-sambamba (10 tasks)](https://github.com/lomereiter/sambamba-bindings/issues?state=open): help to create Ruby bindings to the Sambamba library (processing SAM/BAM files that are commonly used to store aligned nucleotide sequences); requires basic C++ knowledge
* [Sambamba 12 tasks](https://github.com/lomereiter/sambamba/issues?page=1&state=open): D programming tasks for the sambamba bioinformatics tool
* [BioD (5 tasks)](https://github.com/biod/BioD/issues): D programming tasks for Bioinformatics
* [PubliSci (15 tasks)](https://github.com/SciRuby/publisci/issues) Use RDF and the Semantic Web to publish scientific data and results
* [Once-only (15 tasks)](https://github.com/pjotrp/once-only/issues): Ruby controller for submitting jobs to compute clusters (PBS) and the GRID
* One of the tasks listed in the biogems.info website generator is for collating this issue and task information from github in one page. In next year's GSoC and Code-in other projects may benefit from such a tool.