[Model gdrive](https://drive.google.com/file/d/105esXE4a6uQVbzhaljPy1LnUf6v-CoDO/view?usp=sharing)

[Dataset gdrive](https://drive.google.com/file/d/1rlgqlU4AMpfHxHKvPiI_yIIaNQ9e1cxk/view?usp=sharing)

[Notebook](https://gitlab.com/didovgopoly/taste_it/-/blob/master/src/model/Resnet50_feature_extractor.ipynb)

[Original tutorial](https://pytorch.org/tutorials/beginner/finetuning_torchvision_models_tutorial.html)

Дообучил предобученный на imagenet на датасете [Food-101](https://www.kaggle.com/dansbecker/food-101).
1. Заменил FC слой в конце, чтобы классификация была на 101 категорию
1. Обучал только этот слой с lr 3e-4
1. Разморозил всю сеть и обучал сначала с lr 3e-4, затем с lr 1e-4 - в итоге accuracy ~ 83%

Обновленные resnet (eda_ru + povar_ru), обученные на:
1. Тайтлах и ингредиентах - https://drive.google.com/file/d/1udslmO77CcvKKnfY7y-NkbleqC0QsfOz/view?usp=sharing
2. Шагах рецепта - https://drive.google.com/file/d/1qjQW3MUfOc46bEYPIzeFT1wXqJfEIEPJ/view?usp=sharing