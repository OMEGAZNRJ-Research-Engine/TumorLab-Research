# Reproducing the first collection

The archived IMPROVE audits are descriptive and read-only. The original collection README contains the complete instructions, numerical findings, citations, limitations and commands.

1. Change directory to `collections/improve-cross-study-audits`.
2. Create a Python 3.11 virtual environment and install the exact dependencies from `requirements-audit.txt` (platform-compatible builds are required).
3. Run `python -m unittest discover -s tests -p "test_improve_*.py" -v`.
4. For source-dependent analyses, obtain the original archive independently at https://doi.org/10.5281/zenodo.15258883 and store it at `data/raw/improve_cross_study/csa_data.zip` relative to the collection.
5. Run the audit commands in the original collection README. Synthetic graph-distance verification does not require the dataset.

No new model training or numerical experiment is implied by archiving this package. Original source terms apply to separately obtained datasets.
