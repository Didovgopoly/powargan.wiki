Добавлены текстовые эмбеддинги. [01_RuBERT_embeddings.ipynb](https://gitlab.com/didovgopoly/taste_it/-/blob/master/src/model/01_RuBERT_embeddings.ipynb)
В процессе возникла сложность с тем, что 9% рецептов имеют большую длину, чем может обработать RuBERT (512 токенов).

Реализация RuBERT из [DeepPavlov](https://deeppavlov.ai/) позволяет получать эмбеддинги предложений 2 типов: sent_max_embd и sent_mean_embd - они отличаются способом расчета из последнего слоя + attention. Сохранены оба варианта.

Поэтому были получены следующие варианты эмбеддингов:

1. [max_short_embeddings](https://drive.google.com/file/d/1OxQi2Sd1bRMCV_Ms2RBLX3u4H8VqM3pC/view?usp=sharing) и [mean_short_embeddings](https://drive.google.com/file/d/1rtgoSSYnFNV4tPA-pZRxjXUTKubFkZIv/view?usp=sharing) - pickle файлы со словарями, где ключ - id рецепта из датасета, а в каждом элементе сохранены эмбеддинги для:

- 'title': эмбеддинги названия рецепта (768)
- 'ingredients': эмбеддинги ингредиентов (768)
- 'title_ingredients': эмбеддинги строки название_ингредиенты (768)
- 'steps': эмбеддинги каждого шага отдельно (n_steps, 768)

в словарях по 13830 элементов (как и в датасете)

1. [max_long_embeddings](https://drive.google.com/file/d/1F8Njpfs1vrv9KitfqJ39exJUvGP-r1Zj/view?usp=sharing) и [mean_long_embeddings](https://drive.google.com/file/d/1xWXWf2244nq8PWVWDq5T_GGQz9w0QB1w/view?usp=sharing) - pickle файлы со словарями, где ключ - id рецепта из датасета, а в каждом элементе сохранены эмбеддинги для:

- 'all_steps': эмбеддинги строки со всеми шагами (768)
- 'title_all_steps': эмбеддинги строки название_все_шаги (768)
- 'whole_recipe': эмбеддинги строки весь_рецепт (768)

в словарях по 12667 элементов, остальные имели слишком большую длину.

Также в pickle файле [missing_steps.pkl](https://drive.google.com/file/d/1xe61xauPhF7pI6iBGxL8y3hdJnUim2qa/view?usp=sharing) содержится словарь (ключ - id рецепта), а элементы - пара чисел: (количество шагов с пустым описанием, всего шагов). По этому файлу можно будет дополнительно почистить датасет. Всего пропуски имеют 255 рецептов.
