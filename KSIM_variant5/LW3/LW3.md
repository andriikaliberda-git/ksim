# Комп'ютерні системи імітаційного моделювання

# СПм-25-2, **Каліберда Андрій Сергійович**

# Лабораторна робота №3. Використання засобів обчислювального інтелекту для оптимізації імітаційних моделей

Варіант 5, модель у середовищі NetLogo: [Fire Simple Extension 2](http://www.netlogoweb.org/launch#http://www.netlogoweb.org/assets/modelslib/IABM%20Textbook/chapter%203/Fire%20Extensions/Fire%20Simple%20Extension%202.nlogo)

Модель для оптимізації: [Fire_Simple_Extension_2.nlogox](Fire_Simple_Extension_2.nlogox)

## 1. Мета оптимізації

[ЗАПОВНИТИ: завдання варіанта (максимізувати чи мінімізувати який показник), у методичці для варіанта 5 підказки немає]

[ЗАПОВНИТИ: короткий опис моделі, показник (метрика), таблиця керованих параметрів з діапазонами і кроком, розмір простору пошуку]

## 2. Налаштування BehaviorSearch

### Вкладка Model

[ЗАПОВНИТИ: Model file, Setup commands, Go commands, Stop condition, Step limit, специфікація параметрів]

![Вкладка Model](bs_model.png)

### Вкладка Search Objective

[ЗАПОВНИТИ: Goal, Measure, Collected measure, replicates]

![Вкладка Search Objective](bs_objective.png)

### Вкладка Search Algorithm

[ЗАПОВНИТИ: StandardGA і RandomSearch, Evaluation limit, кодування хромосоми, кількість пошуків, параметри GA]

![StandardGA](bs_algorithm_ga.png)

![RandomSearch](bs_algorithm_random.png)

## 3. Результати

![Запуск GA](run_ga.png)

![Запуск RandomSearch](run_random.png)

![Результат GA](result_ga.png)

![Результат RandomSearch](result_random.png)

[ЗАПОВНИТИ: таблиці результатів по кожному пошуку для обох алгоритмів, дані з CSV]

## 4. Порівняння алгоритмів

[ЗАПОВНИТИ: найкращий і середній fitness, запуск останнього покращення, час]

## 5. Перевірка знайдених параметрів у NetLogo

![Перевірка](verify.png)

[ЗАПОВНИТИ: значення параметрів, що перевірялися, і результат прогону]

## Висновки

[ЗАПОВНИТИ: коротко, за реальними даними]
