# Query cases

A query nanopublication holds a SPARQL query that can have **placeholders**: variables whose name starts with an underscore. Whoever runs the query gives values for them as parameters, and the query is **expanded** by writing the values in. The cases here are about which placeholders a query has, what their names say, and what a query expands to.

## What the name of a placeholder says

| Name | Meaning |
| --- | --- |
| `?_x` | The parameter `x` is needed. Its value is written as a literal. |
| `?__x` | Two underscores at the start: the parameter is optional. Without a value, the variable stays as it is. |
| `?_x_iri` | The value is written as an IRI. |
| `?_x_multi` | Any number of values, written as literals into the empty block `values ?_x_multi {}` of the query. |
| `?_x_multi_iri` | Any number of values, written as IRIs into the empty `values` block. |
| `?_x_multi_val` | Like `?_x_multi`. |

The name of the parameter is the name of the placeholder without the underscores at the start and without these endings. Two placeholders can have the same parameter, such as `?_x` and `?_x_iri`.

A literal is written in double quotes, with `\`, `"` and line breaks escaped as `\\`, `\"` and `\n`. An IRI is written in angle brackets.

An optional placeholder for several values that gets no value loses its `values` block, together with a full stop that follows it, so that the variable is free.

## Format

Each `.json` file is one query with what is expected of it:

```json
{
  "description": "A placeholder that ends in _iri stands for an IRI.",
  "sparql": "select ?p ?o where { ?_thing_iri ?p ?o }",
  "placeholders": [
    { "name": "_thing_iri", "param": "thing", "optional": false, "multi": false, "iri": true }
  ],
  "expansions": [
    {
      "description": "The value is written as an IRI in angle brackets.",
      "params": { "thing": ["https://example.org/thing"] },
      "expanded": "select ?p ?o where { <https://example.org/thing> ?p ?o }"
    },
    {
      "description": "A placeholder that is not optional needs a value.",
      "params": {},
      "missing": ["thing"]
    }
  ]
}
```

* **`sparql`**: the query with its placeholders.
* **`placeholders`**: all placeholders of the query, in no particular order. `name` is the name of the variable without the `?`, `param` is the name of its parameter, and `optional`, `multi` and `iri` are what the name says.
* **`expansions`**: what happens for given parameter values. `params` gives a list of values for each parameter. Each expansion has either
  * **`expanded`**: the query that results, or
  * **`missing`**: the parameters that are needed and have no value, in no particular order. The query cannot be expanded then.

## How to use the cases

For each file:

* The placeholders that the implementation finds in `sparql` are the ones in `placeholders`, and it reads the same from their names.
* For each expansion with `expanded`, expanding `sparql` with `params` gives that query. Compare the two after making each run of white space one space, so that an implementation is free in how it sets line breaks and spaces.
* For each expansion with `missing`, expanding is refused, and the parameters reported as missing are the ones listed.

Every query here is valid SPARQL, before and after it is expanded.

## Cases

| File | What it shows |
| --- | --- |
| `literal.json` | A literal placeholder, and how its value is escaped. |
| `iri.json` | An IRI placeholder. |
| `optional.json` | Optional placeholders with and without values. |
| `required-and-optional.json` | Which parameters are missing. |
| `repeated.json` | A placeholder at two places. |
| `name-starting-with-other-name.json` | `?_user` and `?_username` are two placeholders. |
| `shared-parameter.json` | `?_x` and `?_x_iri` get the same value. |
| `multi.json` | Several literals in a `values` block. |
| `multi-iri.json` | Several IRIs in a `values` block. |
| `multi-val.json` | The ending `_multi_val`. |
| `multi-optional.json` | Optional placeholders for several values, whose blocks go when they have no value. |
| `multi-optional-with-dot.json` | The full stop after a block that goes. |
| `multi-values-block-as-written.json` | `VALUES` in capital letters, and white space within the braces. |
| `no-placeholders.json` | Variables without an underscore at the start. |
