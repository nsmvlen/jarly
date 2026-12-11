|Сущность | Поле| Формат данных | Обязательность|Описание| Примечание|
|---|---|---|:---:|---|---|
batch|batch_id|UUID|Y|Синтетический первичный ключ|
batch|product|INT|Y|Внешний ключ. Ссылка на таблицу Product
batch|date|DATE|Y|Дата добавления партии в формате дд.мм.ггг|
batch|quantity|INT|Y|Начальное количество единиц продукта в данной партии| Допустимые значения >0
batch|remaining_quantity|INT|Y|Оставшееся количество единиц продукта в данной партии|Начальное значение поля равно значению поля qantity. Допустимые значения >=0
batch|comment|TEXT||Комментарий к партии подукта|Может содержать информацию об изменении оригинального рецепта или иную информацию
product|product_id|INT|Y|Синтетический первичный ключ
product|category|INT|Y|Внешний ключ. Ссылка на таблицу Category
product|name|TEXT|Y|Назание продукта|Например, "Компот ябочный"
product|volume|INT|Y|Объем продукта в мл|Значение поля >0
category|category_id|INT|Y|Синтетический первичный ключ
caregory|name|TEXT|Y|Название категории продукта|Например "Соленья", "Салат", "Компот"
ing_in_product|ing_in_product_id|INT|Y|Синтетический первичный ключ
ing_in_product|product_id|INT|Y|Внешний ключ. Ссылка на таблицу Product
ing_in_product|ingridient_id|INT|Y|Внешний ключ. Ссылка на таблицу Ingridient
ingridient|ingridient_id|INT|Y|Синтетический первичный ключ
ingridient|name|TEXT|Y|Название ингридиента|Напимер, "огурцы"
event|event_id|INT|Y|Синтетический первичный ключ
event|date|DATETIME|Y|Дата и время совершения операции в формате дд.мм.гггг чч.мм.
event|type|ENUM|Y|Тип события. Допустимые значения: "Добавление", "Списание"
event|description|JSON|Y|Описание события