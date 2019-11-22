# Creating CQs

We need to file [CQs](https://www.eclipse.org/projects/handbook/#ip-cq) for all our dependencies. This wiki page gives a brief overview about how to create a CQ correctly.

## Dependency type

The two most important dependency types are:

* **Prerequisite (prereq)**
  *  Required by Krazo to provide core functionality
* **Works With Dependency (workswith)**
  * Krazo's functionality is enhanced with this dependency 
  * The dependency is required at build-time only

Use the following decision tree for dependency:

* Maven scope is `test`-scoped or only used for testing / for the build (Maven plugins, JUnit, Arquillian adapters, ...)
  * -> **workswith**
* Other scopes:
  * Dependency is used by an extension (Everything in the `ext` directory like Thymeleaf)
    * -> **workswith** 
  * Everything else:
    * -> **prereq**

## Dependency versions

CQs always refer to a specific version of that dependency. However, patch releases don't require a new CQ. So updating a dependency from 1.2.3 to 1.2.7 is fine, but updating to 1.3.0 would require a new CQ.

## Creating the CQ

* Open the [Create a Contribution Questionnaire](https://projects.eclipse.org/projects/ee4j.krazo/cq/create) form.
* Select *Third-Party Code Request*
* Search for the library in the corresponding version.
  * If you find an exact match, select it. Most of the following steps will be skipped in this case. (Piggyback CQs)
  * Otherwise enter the full name of the dependency including it's version
* Now enter the following data into the form:
  * Due Diligence Type:
    * Type A
  * Description
    * "Maven compile-scoped dependency on Foobar x.y.z"
  * Intellectual Property Rights
    * No (in most case)
  * Cryptography
    * No (in most case)
  * Project Website of the Contribution
    * The official site or GitHub repo of the dependency
  * Source URL
    * Something like the GitHub link. I usually also select the corresponding version tag in GitHub before copying the URL which ensures that the link points to the correct version of the source code.
  * License
    * Check `LICENSE` file or project site
  * Other License
    * Usually empty
  * Distribution
    * "Binary only" (Which is actually not correct, but the PMI doesn't allow other values)
  * Modified
    * Unmodified 
* Confirm the preview by clicking "Finish"
* Open the CQ by clicking on the corresponding link which will take you to Ipzilla
* If the dependency is "workswith" add a comment like this:
  * "Please note that this is a workswith-dependency"




