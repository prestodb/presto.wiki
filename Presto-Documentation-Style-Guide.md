# Style and Wording

In general, Presto documentation follows the [GitLab Documentation Style Guide](https://docs.gitlab.com/development/documentation/styleguide/). 

The [GitLab Documentation Style Guide Recommended Word List](https://docs.gitlab.com/development/documentation/styleguide/word_list/) is the page in that guide that has been most helpful. 

If a topic is absent from the GitLab style guide, the following two resources might be helpful: 

* [Google developer documentation style guide](https://developers.google.com/style/), and specifically the [Word list](https://developers.google.com/style/word-list) 
* [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/)

If a topic is in both the GitLab and either or both of the Google or Microsoft style guides, and the guides disagree, follow the GitLab style guide. 

# What Should Be Documented 

[Designing Your Code](https://github.com/prestodb/presto/blob/master/CONTRIBUTING.md#designing-your-code) in CONTRIBUTING.md states:

"_All new language features, new functions, session and config properties, and major features have documentation added_"

If a PR adds a session property, the PR should include documentation for that session property. 

Also see [Documentation](https://github.com/prestodb/presto/wiki/Review-and-Commit-guidelines#documentation) in the [Review and Commit Guidelines](https://github.com/prestodb/presto/wiki/Review-and-Commit-guidelines). 

# Finding Errors and Warnings in Doc Builds

A build of the documentation fails if any warnings or errors are generated during the doc build. 

Local doc builds are helpful to find these warnings and errors, as well as formatting mistakes, before opening a PR. For information on running local doc builds, see [Building the Documentation](https://github.com/prestodb/presto/tree/master/presto-docs#building-the-documentation) in the Presto docs [README](https://github.com/prestodb/presto/blob/master/presto-docs/README.md). 

One common error when adding a new page to the Presto documentation is that new pages are not automatically added to the index page for that topic. For example, if a page documenting a new connector is added in the https://github.com/prestodb/presto/tree/master/presto-docs/src/main/sphinx/connector directory, that page must be added to the [Connectors](https://prestodb.io/docs/current/connector.html) index page at https://github.com/prestodb/presto/blob/master/presto-docs/src/main/sphinx/connector.rst. 

# Frequent comments

* Avoid Latin abbreviations. See the [GitLab documentation style guide recommended word list entry for e.g.](https://docs.gitlab.com/development/documentation/styleguide/word_list/#eg) for discussion and alternatives. 

* Avoid Latin abbreviations. See the [GitLab documentation style guide recommended word list entry for via](https://docs.gitlab.com/development/documentation/styleguide/word_list/#via) for discussion and alternatives. 

* Avoid Latin abbreviations. See the [GitLab documentation style guide recommended word list entry for etc](https://docs.gitlab.com/development/documentation/styleguide/word_list/#etc) for discussion and alternatives. 

* Avoid Latin abbreviations. See the [GitLab documentation style guide recommended word list entry for I.e.](https://docs.gitlab.com/development/documentation/styleguide/word_list/#ie) for discussion and alternatives. 
* Avoid Latin abbreviations. See the [GitLab documentation style guide recommended word list entry for per](https://docs.gitlab.com/development/documentation/styleguide/word_list/#per) for discussion and other alternatives. 

* Use current tense to describe the current state of the product in general, and to improve clarity of action in steps. Avoid future tense. 

* A formatting line should be exactly the same number of characters as the line being formatted.
  
  Examples:

  Good:

  `Plugin Implementation`

  `---------------------`

  Bad:

  `Plugin Implementation`

  `-------------------`

  `Plugin Implementation`

  `-----------------------`
