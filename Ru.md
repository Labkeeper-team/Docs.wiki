Версия вики на русском языке

## Основное

**Labkeeper.io** - онлайн редактор markdown-документов, оснащенный легковесным языком для вычислений, требующих высокой точности, а также инструментарием для эффективной отрисовки формул в различных популярных форматах.

Вся программа делится на **сегменты** различных типов:
* **Вычисление**. Сегмент, который содержит набор python-подобных выражений, которые обсчитываются в процессе компиляции программы, результат вычислений затем может быть автоматически вставлен в любой другой сегмент. Кроме того, вычислитель оснащен гибким синтаксисом для вычисления погрешностей сложных формул.
![image](https://github.com/user-attachments/assets/1961c125-6d8c-4b76-826f-d949947ede2c)
* **Markdown**. Сегмент, который поддерживает весь функционал языка верстки markdown. А также прорисовку формул.
![image](https://github.com/user-attachments/assets/59f01e7a-e15d-4867-8a01-8cbac94bd715)
* **Упрощенные формулы**. Сегмент, который позволяет писать математические выражения без лишнего синтаксиса (как latex).
![image](https://github.com/user-attachments/assets/44e7fd1c-7c14-45ff-8730-89df7e5bcbe7)
* **Latex-формулы**. Сегмент, который представляет собой equation-тег в Latex. Поддерживает прорисовку основной математики.
![image](https://github.com/user-attachments/assets/7e570baa-c911-461d-bddd-4ca8d778cb06)

## Примеры


<table>

<tr>
<td>

### Пример вычисления и вставки в markdown

<pre>
a = 10
b = 2

c = a ^ b
</pre>

<pre>
# Calculating power

Result is ${c}
</pre>

Запустить пример [здесь](https://labkeeper.io)

</td>

<td>

<img src="https://github.com/user-attachments/assets/1854c32f-2db9-4acd-8390-0f73991c5b21" width="1000"/>

</td>

<td>

</td>

</tr>

<tr>
<td>

### Пример с вычислением погрешности для сложной формулы

<pre>
a = 10 # 1
b = 2 # 0.1

c = a ^ b
</pre>

Запустить пример [здесь](https://labkeeper.io)

</td>
<td>

<img src="https://github.com/user-attachments/assets/60a03389-968b-4ef8-b52e-72d91e1d0784" width="1000"/>

</td>
</tr>

<tr>

<td>

### Примеры разнообразных механизмов отрисовки математики

<pre>
# Complex formulas with math $\int$

We can use inline $\frac{1}{2}$ formulas.

Also we can insert latex equations directly:
</pre>

<pre>
a(x, y)U_{xx} + 2b(x, y)U_{xy} + c(x, y)U_{yy} = f(x, y, U, U_x, U_y)
</pre>

<pre>
Or if we are lazy, we can just use simplified math renderer:
</pre>

<pre>
1 / 2 * (1/3) ^ (3/2)
</pre>

Запустить пример [здесь](https://labkeeper.io)

</td>

<td>

<img src="https://github.com/user-attachments/assets/4bf96536-2b97-44d6-aa16-3812368408c0" width="1000"/>

</td>

</tr>

</table>

## Документация к вычислительному языку

