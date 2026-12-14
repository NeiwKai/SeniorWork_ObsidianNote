# Current problem
It seem that Cosine Similarity cannot distinguish the differences, Ref\[1]. Since it fail to capture the different between **Antonym** and **Unrelated** due to low Cosine Similarity score.

![plotted figure](Senior%20work/MR8-10/Attachments/Pasted%20image%2020261214151231.png)
*Source: [Google Colab](https://colab.research.google.com/drive/1k5RQIGEqlJwX9vnqaV4e5dtADkP14bVd?usp=sharing)*

According to figure above, the sentence is encode with *"paraphrase-MiniLM-L6-v2"*. Then plot on graph with the help of PCA for dimension reduction. 
The problem is that Cosine score is similar between **Unrelated** and **Antonym** as seen with {Pair2(0.6932), Pair4(0.6448)}.


# Posible Solution
*Source: [Google Colab](https://colab.research.google.com/drive/1izuIqMVKh7LG3ueSXdqmoEEii5PtFXty?usp=sharing)*
## Pointwise Mutual Information (PMI)
Use concept of contrast hypothesis to identify contrasting word pairs, Ref\[1, 3].
### Macquarie Thesaurus (Corpus of synonym)
Before passing into PMI, check with Thesaurus. However, the limitation is that word outside the Thesaurus will not be able to distinguish contrast, Ref\[1].

## SimCSE
SimCSE fine-tunes all parameters of BERT or RoBERTa using a contrastive cross-entropy loss that pulls semantically equivalent sentences together while pushing unrelated (or contradictory) ones apart, Ref\[2].

According to the [Google Colab](https://colab.research.google.com/drive/1izuIqMVKh7LG3ueSXdqmoEEii5PtFXty?usp=sharing), with implementation from **LLMORPH** the cosine score is different from the code from **Gemeni**. Which **Gemeni** seem to suppress the cosine score for *Unrelated* to be lower to negative.

## Contrastive Learning ★
Contrastive Learning is a Machine Learning paradigm where unlabeled data points are juxtaposed against each other to teach a model which points are similar and which are different.

That is, as the name suggests, samples are contrasted against each other, and those belonging to the same distribution are pushed towards each other in the embedding space. In contrast, those belonging to different distributions are pulled against each other, Ref\[4].

According to the [Google Colab](https://colab.research.google.com/drive/1izuIqMVKh7LG3ueSXdqmoEEii5PtFXty?usp=sharing), with **SimCSE** for embedding model expected to perform better than **BGEsmall**. However it is the opposite, as **SimCSE** only achieve 68% accuracy while **BGEsmall** achieve ~80% accuracy in 50 sample. Other selection of **SimCSE** is not tested, only the *"princeton-nlp/sup-simcse-bert-base-uncased"*.


#### Reference
1. Mohammad, S. M., Dorr, B., Hirst, G., & Turney, P. D. (2013). *"Computing Lexical Contrast."* **Proceedings of the 51st Annual Meeting of the Association for Computational Linguistics (ACL)**., DOI: [10.1162/COLI_a_00143](https://doi.org/10.1162/COLI_a_00143 "To the current version of the paper by DOI")
2. Tianyu Gao, Xingcheng Yao, and Danqi Chen. 2021. [SimCSE: Simple Contrastive Learning of Sentence Embeddings](https://aclanthology.org/2021.emnlp-main.552/). In _Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing_, pages 6894–6910, Online and Punta Cana, Dominican Republic. Association for Computational Linguistics., DOI: [10.18653/v1/2021.emnlp-main.552](https://doi.org/10.18653/v1/2021.emnlp-main.552 "To the current version of the paper by DOI")
3. Samuel B., Sono S. (2022). *"Analyzing text for distinctive terms using pointwise mutual information."*., SOURCE: [click](https://www.pewresearch.org/decoded/2022/07/13/analyzing-text-for-distinctive-terms-using-pointwise-mutual-information/)
4. Rohit Kundu. (2022). *"The Beginner's Guide to Contrastive Learning."*., SOURCE: [click](https://www.v7darwin.com/blog/contrastive-learning-guide) 
