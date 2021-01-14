# Аннотация
Модель эластичности является частым артефактом аналитических систем, созданных для оптимизации цен.
В самом общем случае она описывает зависимость спроса _Q_ на товар от цены _p_.
На практике связь спроса и цены выражается в виде регрессионной модели, а найти зависимость --- значит, обучить эту модель на данных.

В этом проекте предлагает изучить ключевые с т.з. использования на практике свойства PED моделей (устойчивость, адекватность и пр) от характеристик входящих данных, а также предложить варианты, которые позволили бы усовершенствовать классические подходы построения PED моделей относительно этих свойств.

# Хода проекта 
* Ключевые вопросы
  * Исследование зависимости устойчивости результатов классической PED model от объема данных (обучающей выборки)
(совместно)

  * Исследование зависимости устойчивости результатов классической PED model от скрытых характеристик в данных (число изменений цены в истории , спорадичность продаж и т.п.)
  * Разработка алгоритмов (ML) для предсказания эластичности для товаров с отсутствующей историей спроса/продаж
  * Разработка базовых алгоритмов (ML) для предсказания эластичности для товаров с недостающей историей продаж

* [backlog](https://github.com/aromanenko/RobustPED/projects/1#column-12085298)


# [Описание PED модели](https://github.com/aromanenko/RobustPED/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-PED-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8)

# Литература
## Вводная 
1. https://www.toptal.com/finance/pricing-consultants/price-elasticity-of-demand 
2. https://www.statworx.com/at/blog/food-for-regression-using-sales-data-to-identify-price-elasticity/ 
3. PED with R (classic approach) https://towardsdatascience.com/price-elasticity-data-understanding-and-data-exploration-first-of-all-ae4661da2ecb 
4. Elasticity for small datasets (Python): https://towardsdatascience.com/calculating-price-elasticity-of-demand-statistical-modeling-with-python-6adb2fa7824d 
## Основная
* http://rpierse.esy.es/rpierse/files/ec7.pdf - это статья/лекция про системы одновременных уравнений, проблемы при оценке уравнений по отдельности (игнорирование факта наличия второго уравнения) и методы оценки системы.
* https://bookdown.org/ccolonescu/RPoE4/simultaneous-equations-models.html - это пример оценки СОУ в R, как раз по задаче оценки спроса/эластичности спроса. Там сказаны также проблемы модели.
* http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.177.454&rep=rep1&type=pdf - интересует статья Dynamic Pricing with Neural Network Demand Models and Evolutionary Algorithms (p.223).
* http://www.math.tau.ac.il/~fibich/Manuscripts/elasticity_JAMS.pd - The Dynamics of Price Elasticity of Demand in the Presence of Reference Price Effects
* https://faculty.darden.virginia.edu/GBUS8630/doc/M-0805.pdf - DESIGN OF PRICE AND ADVERTISING ELASTICITY MODELS
* https://hal.archives-ouvertes.fr/hal-01942038/document - Machine Learning Methods to Perform Pricing Optimization. A Comparison with Standard GLMs
* https://www.casact.org/pubs/forum/13spforum/CompleteSpring2013.pdf Beyond the Cost Model: Understanding Price Elasticity and Its Applications
## Расширение кругозора 
* https://www.researchgate.net/publication/304451734_Cenovaa_elasticnost_sprosa_s_pamatu - Память эластичности


