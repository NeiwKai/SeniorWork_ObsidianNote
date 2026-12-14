# Goal
Good paraphrase text should remain the core idea, context. Therefore it should be similar as original text. 

# Posible Solution
*Source: [Google Colab](https://colab.research.google.com/drive/1OryCLjukE--0dj2J7v6MiotqEhCyyM-X?usp=sharing)*
## Paraphrase embedding model + Cosine Similarity
In this case cosine similarity shine bright. With reliable paraphrase embedding model, it should capture and given similar vectors as original text.

The *"Qwen/Qwen3-Embedding-0.6B"* is selected due to lightweight with only 600M parameters Ref\[1]\. However there are also *"Qwen/Qwen3-Embedding-4B"* and *"Qwen/Qwen3-Embedding-8B"* which are much larger parameters.

#### Reference
1. Zhang, Yanzhao and Li. (2025)., *"Qwen3 Embedding: Advancing Text Embedding and Reranking Through Foundation Models."*, SOURCE: [click](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B)
