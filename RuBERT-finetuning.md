Потюненный BERT на корпусе текстов с названиями и шагами рецептов:
https://drive.google.com/drive/folders/1CalJD4j01BMdOs1q0rKpmm4pBDFsCo-W?usp=sharing

Ноутбук для тюнинга: [bert_tuning.ipynb](https://gitlab.com/didovgopoly/taste_it/-/blob/master/src/rubert_finetuning/bert_tuning.ipynb)

Загружать веса так:
```
tokenizer = BertTokenizer.from_pretrained("DeepPavlov/rubert-base-cased")
rubert = BertModel.from_pretrained(f'{drive_path}/rubert_finetuning')
```