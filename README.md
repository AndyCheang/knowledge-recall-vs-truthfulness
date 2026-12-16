# Do LLMs Really Know What They Don’t Know? Internal States Mainly Reflect Knowledge Recall Rather Than Truthfulness

Chi Seng Cheang, Hou Pong Chan, Wenxuan Zhang, Yang Deng. Findings of ACL 2026.

- **Paper:** https://aclanthology.org/2026.findings-acl.34/
- **Dataset:** https://huggingface.co/datasets/chiseng-cheang/knowledge-recall-vs-truthfulness

```python
from datasets import load_dataset
llama = load_dataset("chiseng-cheang/knowledge-recall-vs-truthfulness", "llama3_8b")
mistral = load_dataset("chiseng-cheang/knowledge-recall-vs-truthfulness", "mistral_7b")
```

## Citation

```bibtex
@inproceedings{cheang-etal-2026-llms,
    title = "Do {LLM}s Really Know What They Don{'}t Know? Internal States Mainly Reflect Knowledge Recall Rather Than Truthfulness",
    author = "Cheang, Chi Seng  and
      Chan, Hou Pong  and
      Zhang, Wenxuan  and
      Deng, Yang",
    editor = "Liakata, Maria  and
      Moreira, Viviane P.  and
      Zhang, Jiajun  and
      Jurgens, David",
    booktitle = "Findings of the {A}ssociation for {C}omputational {L}inguistics: {ACL} 2026",
    month = jul,
    year = "2026",
    address = "San Diego, California, United States",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.findings-acl.34/",
    doi = "10.18653/v1/2026.findings-acl.34",
    pages = "713--730",
    ISBN = "979-8-89176-395-1",
    abstract = "Recent work suggests that LLMs ``know what they don{'}t know'', positing that hallucinated and factually correct outputs arise from distinct internal processes and can therefore be distinguished using internal signals.However, hallucinations have multifaceted causes: beyond simple knowledge gaps, they can emerge from training incentives that encourage models to exploit statistical shortcuts or spurious associations learned during pretraining.In this paper, we argue that when LLMs rely on such learned associations to produce hallucinations, their internal processes are mechanistically similar to those of factual recall, as both stem from strong statistical correlations encoded in the model{'}s parameters.To verify this, we propose a novel taxonomy categorizing hallucinations into Unassociated Hallucinations (UHs), where outputs lack parametric grounding, and Associated Hallucinations (AHs), which are driven by spurious associations. Through mechanistic analysis, we compare their computational processes and hidden-state geometries with factually correct outputs.Our results show that hidden states primarily reflect whether the model is recalling parametric knowledge rather than the truthfulness of the output itself. Consequently, AHs exhibit hidden-state geometries that largely overlap with factual outputs, rendering standard detection methods ineffective. In contrast, UHs exhibit distinctive, clustered representations that facilitate reliable detection."
}
```
