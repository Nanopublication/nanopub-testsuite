# ☑️ Nanopublication Test Suite

A test suite for Trusty URIs and Nanopublication implementations

## Test suites

* The files in the **`valid`** and **`invalid`** folders of the test suite should only be used to validate nanopublications (not transform/sign). Note there are several valid ways to transform a pre-trusty nanopub into a trusty/signed one. This involves the decisions on how to introduce the trusty code, in particular when and how to add extra characters before and after, and more importantly how and in what order to Skolemize the blank nodes.

* Every file in the **`invalid`** folder must be rejected, so make sure your tests cover all of its subfolders (`plain`, `trusty` and `signed`). Several files in `invalid/signed` have a valid trusty URI and can only be caught by verifying the signature.

* The files in the **`transform`** folder show examples of how nanopubs can be transformed to trusty ones (and signing), but this is not fully deterministic (as it would open the notorious problem of graph normalization). For our tests we used the signer ORCID "https://orcid.org/0000-0000-0000-0000" and signed the nanopublications in /transform/plain with the keys in /signed/rsa-key1/ and /signed/rsa-key2/ and then compare the resulting nanpub hash code with the one in the corresponding directory (*.out.code).   

* The files in the **`templates`** folder are about nanopublications that are made from templates. Every file in `templates/compliant` complies with the templates it names, and no file in `templates/noncompliant` does. The templates are in `templates/nanopubs`, so that nothing has to be retrieved from the network. See [templates/README.md](templates/README.md).

* The files in the **`queries`** folder are about the placeholders of SPARQL queries in query nanopublications: which placeholders a query has, and what the query expands to for given parameter values. Each file is one query with what is expected of it, in JSON. See [queries/README.md](queries/README.md).

## Existing implementations

* Java: https://github.com/Nanopublication/nanopub-java
* Python: https://github.com/Nanopublication/nanopub-py
* JavaScript: https://github.com/Nanopublication/nanopub-js
* Rust/multi: https://vemonet.github.io/nanopub-rs/
