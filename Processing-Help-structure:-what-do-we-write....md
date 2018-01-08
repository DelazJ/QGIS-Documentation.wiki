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
***

## Title: Algorithm names
**Decided**
- Add an anchor at the top of each algorithm, built based on the following sequencing: provider_namewithunderscore ie `qgis_bounding_boxes`, `qgis_buffer`... Is that naming compatible with what is expected from the QGIS application help system?
- Name the algorithm like in the application

**Question**

- For the algs that have a dedicated icon, do we add one near their name (see https://github.com/qgis/QGIS-Documentation/issues/2216)?
  - Pro: it will help user to quickly identify features
  - Cons: it may appear in the table of contents. Is that undesirable?

## Description
A description should mention the following information
1. what it does:
   1. a first short sentence specifying the operation that is done, the kind of expected result. eg,
   > Creates
   1. more information whether it uses some variables

1. whether it creates a new layer or not (we should reuse the same sentence 



Call # | Value | 
------- | ----- |
toto | tata |


### Parameters
Each parameter used by the algorithm should be mentioned with type of values (and default value if concerned)
#### Input layer
We should avoid description like 
> ``Input Layer`` [vector: any]
>
> Input vector layer

and prefer description like 
> ``Input Layer`` [vector: any]
>
> Vector layer to select the features from


