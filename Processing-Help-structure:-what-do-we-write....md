Hi,

Processing help is being rewritten. Some PRs have been already proposed, reviewed and merged. The general structure of the help of an algorithm has been set through discussion. However, this knowledge of the already made decisions is nowhere available, unless inspecting pull requests discussions. This makes pull requests review hard because reviewer is not always sure whether this content should be put there or not, if that hadn't been already discussed and he can even become schizophrenic, asking something here and the opposite few lines later... 

This is an attempt to formalise the algorithm help. It could sound bureaucratic for some of us but a reviewer should not be lost when contributing, should not worry about his comment contradicting any previous decision or being too much exigent for the writer. So i personally need it and am convinced that it'll improve things:

- everybody knows what has to be provided for each section, hence reviewing will just help to improve text instead of discussing whether it's a place for an information or not
- we can quickly identify what is missing
- we avoid repeating same demands
- we avoid asking a change in one place and its contrary few lines later
- we ensure the same structure, not only for section titles but also in the provided contents
- we help users to identify the sequencing of information
- we can reuse sentences, helping translators to minimize their effort and easily figure out the context of translation
- it could be reused as Processing help guidelines
- …

## Title: Algorithm names
- An anchor is currently placed at the top of each algorithm, built based on the following sequencing: provider_namewithunderscore ie `qgis_bounding_boxes`, `qgis_buffer`... Is that compatible with what is expected from the QGIS application help system?
- Do we add an icon near the name (for those algs that have a dedicated one)? (see https://github.com/qgis/QGIS-Documentation/issues/2216)
  - Pro: it will help user to quickly identify features
  - Cons: it may appear in the table of contents. Is that undesirable?









