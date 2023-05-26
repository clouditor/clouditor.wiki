# Conventions.md
* If discussion about code stuff occurs you can refer to this page since we agreed on it
* unexported struct/variable naming of acronyms: all lower case (e.g., jwks, url) vs first letter low and rest upper case (jWKS, uRL) 
* "Struct XXX has methods on both value and pointer receivers. Such usage is not recommended by the Go Documentation."
* svc as abbreviation for `Service` struct
* e for evidecne
* ar for assessment result?
* er for evaluation result? (if that is introduced in anathekas PR)
* No exported struct should start with the package name to avoid repetition
* Maybe say something like "We follow Best Practices like Effective Go and XXX except the points above/below". Or we list everything from effective go that is important to us and mention effective go. Or List of conventions and say "if unsure use effective go and XXX conventions"
* Structure in go file: first structs and then functions. Helper functions directly after function under help or completely at the end of the file?
* Imports:
    * Sorting of imports. 2 Groups vs 3 groups? This would be nice: 1. core library dependencies 2. Clouditor dependencies 3. external dependencies? (But goimports with grouping sorts 1. core 2. external 3. Clouditor)
    * alias with underscore (as opposed to go convention with all lower case)
* branch naming
* Clarify why we generate API files and push them to repo
* Tests:
    * Naming scheme for test function
    * Naming for test case names (table tests)
    * Ordering of test cases, e.g. happy paths first, then errors vs returning point in function (unit/table tests)
    * Structure of table tests
    * Where to store Consts, mocks ect. and when to store them only locally
    * Ordering of tests should follow Ordering of functions to test (unit tests)
* Proto: Ordering of imports
* Proto: Indexing of properties
* Proto: Ordering of fields
* Errors in separate errors.go files
    * maybe also the error messages with its verbs? ([Link](https://github.com/clouditor/clouditor/discussions/438))
* Metrics:
    * Rego: How to set Rego fields (when a metric is applied. Nil vs empty)
    * File naming scheme, e.g. SCOPE_ADJ_XXX (crypto_encrypted_storage). Or maybe include sth. related to Ontology, e.g. overarching sec feature

# Architecture.md
* Description of the general architecture structure

# Deployment.md
* Description of how the Clouditor can be deployed
* Local, Docker
* Maybe this will be added to main README
* Deployment comprise the usage with UI (and maybe Codyze in the future)

# Development.md (or sth. similar)
* How to import proto files in different IDEs (IDEA and Code)

# API Readme
* [Each API directory should have the following standard layout: ...  README.md - The general information about the API service](https://cloud.google.com/apis/design/directory_structure)
* Description about the usage of external tools connecting to Clouditor
* Via gRPC
* Via gateway (at rest)

# Main README
* Add pictures (UI)
* More text
* Change about message? ("The Clouditor is a tool to support continuous cloud assurance. Developed by Fraunhofer AISEC.")
* https://github.com/clouditor/clouditor/discussions/804

# Git and Github things
* Commit naming: \<Verb in presence\>, max 50 chars
* I would like scope prefix: \<Scope\>:\<Verb\>... but others not since we use labels but these labels you can't see in main commit
* See https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/
* Code Owner Rule: Per code area (=label) at least two responsible maintainer (thus, there likely is always sb. to review or be available for help)
* Nicely welcome first time issuer/PRs/Discussion/...

# Code of Conduct

# Glossary
* AWS Amazon Web Services
* Az Azure
* ...