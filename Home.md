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
* http://rpierse.esy.es/rpierse/files/ec7.pdf - это статья/лекция про системы одновременных уравнений, проблемы при оценке уравнений по отдельности(игнорирование факта наличия второго уравнения) и методы оценки системы.
* https://bookdown.org/ccolonescu/RPoE4/simultaneous-equations-models.html - это пример оценки СОУ в R, как раз по задаче оценки спроса / эластичности спроса. Там сказаны также проблемы модели.
* http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.177.454&rep=rep1&type=pdf
* Dynamic Pricing with Neural Network Demand Models and Evolutionary Algorithms (p.223).
* The Dynamics of Price Elasticity of Demand in the Presence of Reference Price Effects
* http://www.math.tau.ac.il/~fibich/Manuscripts/elasticity_JAMS.pd

*  https://faculty.darden.virginia.edu/GBUS8630/doc/M-0805.pdf	
* DESIGN OF PRICE AND ADVERTISING ELASTICITY MODELS
*  
* Machine Learning Methods to Perform Pricing Optimization. A Comparison with Standard GLMs
* Считают ли эластичность?
* Как работает их оптимизация цены (крупными блоками)
* Есть ли среди литературы, так которая 1) критикует стандартный классический подход; 2) обращает внимание на проблемы малых данных;

* https://www.casact.org/pubs/forum/13spforum/CompleteSpring2013.pdf Beyond the Cost Model: Understanding Price Elasticity and Its Applications


