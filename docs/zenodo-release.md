# Zenodo release procedure

The default branch is `main`. Zenodo's GitHub integration tracks repository releases, not ordinary branch pushes.

Before publication:
- Confirm GitHub repository visibility is Public.
- Confirm the rights holder has approved the included material and record-level license. The preserved IMPROVE collection is MIT-licensed; the repository-wide license has not yet been selected.
- Review creator name, affiliation, and any ORCID to add. Do not enter an unverified identifier.
- Verify that the desired commit is the release target and that the repository contains no restricted source data, unpublished inventions, or private weights.

Then:
1. Sign in to https://zenodo.org/ and authorize GitHub access to the organization and repository.
2. Enable this repository at https://zenodo.org/account/settings/github/ (refresh the list if necessary).
3. In GitHub, create and publish a release targeting the verified `main` commit; proposed initial tag: `v0.1.0`.
4. Check the Zenodo record, its archived files, creator attribution, license, and DOI.
5. Add the verified DOI to the repository citation documentation for subsequent releases.

Do not publish the initial release before enabling the integration. No DOI, release tag, or Zenodo record is claimed by this preparation commit. Metadata in .zenodo.json takes precedence over CITATION.cff during GitHub ingestion; review license explicitly because an omitted license can trigger Zenodo's default.

Official metadata guidance: https://help.zenodo.org/docs/github/describe-software/
