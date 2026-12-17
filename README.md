<div align="center">
  <img src="assets/research-header.svg" alt="Aarya Vashishth · Structural bioinformatics and AI-driven drug discovery" width="760">
  <p>
    <strong>MSc Bioinformatics · University of Edinburgh · 2025–2026</strong><br>
    Seeking PhD and research roles in computational structural biology and AI-driven drug discovery
  </p>
  <p>
    <a href="https://www.linkedin.com/in/aarya-vashishth-269930237/">LinkedIn</a>
    &nbsp;·&nbsp;
    <a href="mailto:aaryavashishth@gmail.com">Email</a>
    &nbsp;·&nbsp;
    <a href="https://abioinformatics.blogspot.com/">Science writing</a>
  </p>
</div>

---

## Selected research

### AI-Enhanced Ab initio Fragment-Based Design of Synthesizable TDP-43 Binders

*MSc dissertation researcher · University of Edinburgh · May–Aug 2026*

**Research question:** How can computational screening prioritise fragments for testing against a flexible protein surface?

I designed a workflow to prioritise fragments against the flexible TDP-43 RNA-recognition domains. I selected receptor conformers, ran ensemble docking, used ProLIF to examine contacts, and combined reaction-constrained elaboration with SCORCH 2.0 rescoring.

**Limitations:** Computational ranks depend on the structures and scoring methods used. Experimental measurements are needed to establish binding and activity.

<details>
<summary>Illustrated workflow and runnable example</summary>

This teaching example uses generic steps and invented ranks.

```mermaid
flowchart TD
    A[Compare receptor structures] --> B[Score candidate poses]
    B --> C[Compare ranks across structures]
    C --> D[Prioritise candidates for testing]
```

Run with Python 3. The median rank gives a simple summary across structures.

```python
from statistics import median

ranks = {'A': (1, 2, 3), 'B': (3, 1, 1), 'C': (2, 3, 2)}
print(sorted(ranks, key=lambda candidate: (median(ranks[candidate]), candidate)))
```

Expected output: `['B', 'A', 'C']`. A and C tie on median rank, so the candidate ID breaks the tie.

</details>

### Molecular bioactivity modelling

*Cheminformatics prototype*

I built a Python prototype that queries ChEMBL, computes six RDKit descriptors, and trains an XGBoost classifier. Evaluation on held-out chemical scaffolds remains pending.

**Evidence** · [Repository](https://github.com/aaryavashishth-beep/Novel-Molecules-using-XGBoost) · [Modelling code](https://github.com/aaryavashishth-beep/Novel-Molecules-using-XGBoost/blob/main/xgboost_dd_version_1)

## Skills in practice

| Skill | Where to see it |
| :--- | :--- |
| Ensemble docking and interaction analysis | Edinburgh MSc dissertation |
| Molecular descriptors and classification | [RDKit, scikit-learn, and XGBoost prototype](https://github.com/aaryavashishth-beep/Novel-Molecules-using-XGBoost/blob/main/xgboost_dd_version_1) |
| Model interpretation | Edinburgh MSc dissertation |

## Publications and writing

- **First author, 2024** · [TDP-43: A Common Thread in Neurodegeneration and Cancer (Review)](https://scholarlist.org/researcher/0009-0000-4867-0140)
- **Co-author, 2024** · [Molecular Mechanics Demonstrate S-COMT as promising therapeutic receptor when analyzed with secondary plant metabolites](https://doi.org/10.1016/j.jics.2024.101391)
- **Science writing** · [A’s Bioinformatic World](https://abioinformatics.blogspot.com/)
