COVID-19 Tweet Sentiment Classification (BERT, RoBERTa, DeepSeek)

This project presents a comparative study of transformer-based models for three-class sentiment classification (Negative, Neutral, Positive) on COVID-19 Twitter data. The study evaluates BERT, RoBERTa, and a compact 1.3B-parameter DeepSeek model under a unified experimental framework.

Overview

Social media platforms provide valuable real-time insights into public health trends. This project focuses on analyzing COVID-19-related tweets using modern NLP techniques to classify sentiment and understand public response.

The work emphasizes:
- Model comparison under identical conditions  
- Efficient fine-tuning using LoRA and quantization  
- Performance analysis across sentiment classes  

Models Used

- **BERT** – Strong baseline encoder model  
- **RoBERTa** – Improved robustness over BERT  
- **DeepSeek (1.3B)** – Efficient large language model with LoRA-based fine-tuning  

Methodology

- Data preprocessing (cleaning, normalization, emoji handling)
- Label mapping (5-class → 3-class)
- Fixed dataset splits for fair comparison
- Tokenization using model-specific tokenizers
- Training with:
  - Cross-entropy loss
  - AdamW optimizer
  - LoRA (Low-Rank Adaptation) for DeepSeek
  - 4-bit quantization for memory efficiency

Results
- BERT achieved the most balanced performance across all classes  
- DeepSeek showed strong efficiency but struggled with Neutral class classification  
- Neutral sentiment remains the most challenging category across models  

Key Contributions

- Standardized evaluation framework across all models  
- Efficient adaptation of DeepSeek using LoRA and quantization  
- Detailed class-wise performance and confusion matrix analysis  
- Insight into challenges of sentiment classification in noisy social media data  

Key Insights

- Transformer models are highly effective for social media sentiment analysis  
- Efficiency-focused models (DeepSeek) can perform competitively under limited resources  
- Neutral sentiment classification remains a major challenge  

Tech Stack

- Python  
- PyTorch  
- HuggingFace Transformers  
- NumPy, Pandas, Matplotlib  

Future Work

- Improve Neutral class performance  
- Explore hybrid fine-tuning strategies  
- Apply models to real-time public health monitoring systems  

