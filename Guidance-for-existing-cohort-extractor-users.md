This page should link to concepts that relate to explaining ehrQL from the perspective of users that already have experience with cohort-extractor.

:warning: If you are learning ehrQL without having any experience of using cohort-extractor, the content here may be less relevant for you.

# How does ehrQL relate to cohort-extractor?

* ehrQL is intended to eventually replace the existing OpenSAFELY cohort-extractor tool.
  * ehrQL uses dataset definitions in place of [cohort-extractor's study definitions](https://docs.opensafely.org/study-def/).
  * ehrQL's dataset definitions have the same goal as study definitions: extracting populations of interest for a research study.
  * cohort-extractor will be maintained in the immediate future, but new features and datasets will only likely be implemented in ehrQL.
* The rest of the OpenSAFELY platform remains unchanged.
   * In principle, provided that ehrQL supports all the features that you need, then you could replace any cohort-extractor steps in an existing OpenSAFELY project with ehrQL instead.

# Does ehrQL do everything that cohort-extractor already does?

* The goal is to make ehrQL a complete replacement for cohort-extractor.
* ehrQL can already be used to complete many of the kinds of data query extraction that cohort-extractor was used for.
* However, development is still ongoing.
    * Some features

# Why is ehrQL being developed?
…

# How do I replicate a certain behaviour from cohort-extractor?
…