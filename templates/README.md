# Template cases

A nanopublication can be made by filling in templates: one for its assertion, one for its provenance, and any number for its publication info. It names them in its publication info, with `nt:wasCreatedFromTemplate`, `nt:wasCreatedFromProvenanceTemplate` and `nt:wasCreatedFromPubinfoTemplate` (`nt:` is `https://w3id.org/np/o/ntemplate/`). The cases here are about whether a nanopublication **complies** with the templates it names, that is, whether it is what filling them in would give.

## Folders

* **`compliant`**: nanopublications that comply with the templates they name.
* **`noncompliant`**: nanopublications that do not. Each has one thing wrong with it, which its file name says.
* **`nanopubs`**: the nanopublications that can be retrieved while a case is checked. These are the templates, and one nanopublication that a template takes its possible values from. Each file is named after the artifact code of its nanopublication.

## How to use the cases

Check every file in `compliant` and `noncompliant`, with the files in `nanopubs` as the only nanopublications that can be retrieved. Nothing has to come from the network: a nanopublication that is not in `nanopubs` counts as one that cannot be retrieved, and one case depends on that.

* Every file in `compliant` must be found to comply.
* Every file in `noncompliant` must be found not to comply.

The cases say no more than this. How an implementation reports what is wrong, and what it warns about in a nanopublication that complies, is up to it.

All files are valid nanopublications with a trusty URI. The ones that were published are signed, and the others are not.

## What makes a nanopublication not comply

* A statement of a template that is not optional has no triple.
* A triple of the assertion or the provenance belongs to no statement of the template.
* A value breaks a constraint of its placeholder: it is a literal where an IRI is expected or the other way round, it does not match the pattern, it has another datatype, or it is not among the values to choose from.
* A statement that is not repeatable has more than one value.
* A template that is named cannot be retrieved, or is a template for another graph.
* The nanopublication lacks a type that its assertion template sets with `nt:hasTargetNanopubType`.

What does not matter:

* A graph for which no template is named is not checked.
* A triple of the publication info that no publication info template has a statement for. Tools add such triples, for example the creation time, the label, the types and the signature.
* Two publication info templates that give the same triple.

## The template of the test suite

Most cases are made from one assertion template, `RAW5LMj4XravAwKg0O-ZZAYaYixVCWFkvxq5ds-Be4hEE` ("Describing a thing"). It exists only in this test suite and is not published. It has one statement for each kind of constraint:

| Statement | Triple | Constraint |
| --- | --- | --- |
| `st1` | `?thing rdfs:label ?name` | required; the name matches the pattern `[A-Z].*` |
| `st2` | `?thing rdfs:comment ?comment` | optional |
| `st3` | `?thing ex:count ?count` | optional; the count is an `xsd:integer` |
| `st4` | `?thing ex:status ?status` | optional; the status is `ex:Draft` or `ex:Final` |
| `st5` | `?thing rdfs:seeAlso ?link` | optional and repeatable; the link is an IRI |

It also sets the nanopublication type `ex:Thing` (`ex:` is `http://example.org/`). The other templates are published ones: "Attributed to myself/others" for the provenance (`RA7lSq6M…`), and "Creator" (`RAukAcWH…`), "License" (`RA0J4vUn…` and its later version `RACJ58Gv…`) and "Supersedes previous version" (`RAoTD7ud…`) for the publication info.

## Cases

### `compliant`

| File | What it shows |
| --- | --- |
| `basic.trig` | The required statement, and the triples that tools add to the publication info. |
| `optional-statements-given.trig` | All optional statements, and two values for the repeatable one. |
| `no-templates-named.trig` | No template is named, so nothing is checked. |
| `triple-not-in-pubinfo-templates.trig` | A triple in the publication info that no template has a statement for. |
| `two-pubinfo-templates-for-one-triple.trig` | Two versions of the license template are named, and one license triple serves both. |
| `pubinfo-template-statement-given.trig` | The "Supersedes" template is named, and its triple is there. |
| `value-among-values-of-other-nanopub.trig` | The citation template `RAiTfCYC…` takes its citation types from the nanopublication `RAZt5kzf…`, and the type used is one of them. |
| `published-grlc-query.trig` | A published and signed nanopublication, made from the template `RAEFAt-Q…` for queries. |
| `published-view.trig` | A published and signed nanopublication, made from the template `RArrCwM8…` for views, which has grouped and repeated statements. |

### `noncompliant`

| File | What is wrong |
| --- | --- |
| `required-statement-missing.trig` | No triple for `st1`, which is required. |
| `triple-not-in-assertion-template.trig` | An assertion triple with a predicate that the template does not have. |
| `triple-not-in-provenance-template.trig` | A provenance triple with a predicate that the template does not have. |
| `second-value-for-single-statement.trig` | Two names, for a statement that is not repeatable. |
| `value-not-matching-pattern.trig` | A name that starts with a small letter. |
| `value-of-other-datatype.trig` | A count that is a string. |
| `value-not-among-choices.trig` | A status that is neither `ex:Draft` nor `ex:Final`. |
| `literal-for-iri-placeholder.trig` | A literal as the link. |
| `iri-for-literal-placeholder.trig` | An IRI as the name. |
| `nanopub-type-missing.trig` | The type `ex:Thing` is not given. |
| `template-not-available.trig` | The assertion template that is named is not in `nanopubs`. |
| `assertion-template-named-for-provenance.trig` | The assertion template is named as the provenance template. |
| `pubinfo-template-statement-missing.trig` | The "Supersedes" template is named, and its triple is not there. |
| `value-not-among-values-of-other-nanopub.trig` | A citation type that is not among the ones the nanopublication `RAZt5kzf…` lists. |

## Adding a case

Write the nanopublication with a temporary URI (`http://purl.org/nanopub/temp/…`), and give it its trusty URI, for example with `np mktrusty` of [nanopub-java](https://github.com/Nanopublication/nanopub-java). A case for `noncompliant` should have one thing wrong with it, and be named after that. A new template goes into `nanopubs`, in a file named after its artifact code.
