# Structural Explainability: Security Practices Bibliography

[![Docs Site](https://img.shields.io/badge/docs-site-blue?logo=github)](https://structural-explainability.github.io/se-bibliography-cs-security/)
[![Repo](https://img.shields.io/badge/repo-GitHub-black?logo=github)](https://github.com/structural-explainability/se-bibliography-cs-security)
[![Python 3.15](https://img.shields.io/badge/python-3.15%2B-blue?logo=python)](./pyproject.toml)
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)](./LICENSE)

> A curated bibliography on professional security practices and computing education,
> with an emphasis on graduate computer science and applied analytics.

## Scope

This bibliography includes contributions relevant to:

- Security education, professional competencies, and curriculum integration.
- Authentic project-based learning and assessment of secure development practices.
- Secure software design, development, and threat modeling.
- Software supply chain security, dependency assurance, and component identity.
- Software bills of materials (SBOMs), provenance, and attestations.
- DevSecOps and continuous integration and delivery (CI/CD) security.
- Security standards, frameworks, guidance, and practitioner resources.

This is a curated and evolving bibliography with a limited scope.

## Bibliography

The [keyword vocabulary](references-keywords.md)
documents the supplied metadata dimensions.

The canonical bibliography is maintained in
[references-curated.bib](references-curated.bib) using BibTeX.

References are organized into sections
and enriched with keywords to support
exploration across multiple research areas.

Each publication appears only once in the bibliography,
even when relevant to multiple areas.

Bibliographic identifiers, publication metadata,
and source links are preserved where available.

## Curation

Inclusion is guided by relevance to the investigation.
Curator-supplied keywords and annotations support discovery
and exploration and remain distinct from authors'
original contributions.

## Context

The collection supports research on integrating security practices into
routine professional computing projects across the curriculum.
The bibliography does not presume a particular taxonomy or grouping.

## Contributing

Contributions that improve the accuracy, completeness,
or usefulness of the collection are welcome.
Proposed additions should identify the publication
and explain its relevance to the scope of the bibliography.
Proposed changes are subject to editorial review.

See [CONTRIBUTING.md](CONTRIBUTING.md) for instructions
on adding entries to [references-contributed.bib](references-contributed.bib).

## Analysis

Analysis and visualization are provided by
[se-bibliography](https://github.com/structural-explainability/se-bibliography).

```shell
uvx --python 3.15 se-bibliography@latest validate

uvx --python 3.15 se-bibliography@latest build --public-base-url https://structural-explainability.github.io/se-bibliography-cs-security/

uv run python -m zensical serve --open
```

## Status

The draft collection is evolving and is not
a completed literature review.

## Citation

See [CITATION.cff](CITATION.cff) for citation information.

Individual scholarly contributions should be attributed
to their original authors.

## License

See [LICENSE](LICENSE) for repository licensing information.

Referenced publications and external resources remain
subject to their respective licenses and terms of use.
