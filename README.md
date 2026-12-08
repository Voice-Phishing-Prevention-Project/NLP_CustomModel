# NLP_CustomModel — Voice-phishing text classifiers

Part of the [AI Voice-Phishing Prevention Project](https://github.com/Voice-Phishing-Prevention-Project).
Classifies a call transcript as **phishing** or **normal**.

## Notebooks

| Notebook | Model |
|---|---|
| `Custom_Model_R_KrBIRD(1).ipynb` | KoBigBird + KR-BERT combined classifier (R-BERT-style entity pooling) |
| `Custom_Model_RoBIRD.ipynb` | Custom-model variant (RoBIRD) |
| `Custom_Model_R_Roberta.ipynb` | Custom-model variant with RoBERTa |
| `Model_Deberta_training code.ipynb` | DeBERTa fine-tuning |
| `Final_inference code.ipynb` | Load a trained model and classify new transcripts |

All notebooks were written for Google Colab (GPU runtime) with Hugging Face `transformers`.

## Data

- 370 phishing transcripts (Financial Supervisory Service, STT via AWS Transcribe) and 9,698 normal call-center transcripts (AI Hub).
- Phishing text augmented to 15,612 samples (word insertion, word deletion, grammar change, keyword-based).
- Data files are **not** included (source licenses do not allow redistribution).

## Results and an honest caveat

The training notebooks report near-perfect test accuracy (≈0.999). That number should be read with care: augmentation was applied **before** the train/test split, so variants of the same original call can appear on both sides. On 20 newly collected transcripts that were not used in training, the final model classified **19 of 20** correctly.

A cleaner evaluation would split by original call before augmenting.

## Paper

김태경, 박은주, 박지원, 한아림, *NLP 알고리즘을 활용한 AI 보이스피싱 탐지 솔루션*, ACK 2023 (한국정보처리학회 추계학술발표대회).
