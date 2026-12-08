<h2><a href="https://codeforces.com/contest/1669/problem/B" target="_blank" rel="noopener noreferrer">1669B — Тройка</a></h2>

| | |
|---|---|
| **Difficulty** | 800 |
| **Language** | PyPy 3-64 |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [Codeforces 1669B](https://codeforces.com/contest/1669/problem/B) |

## Topics
`implementation` `sortings`

---

## Problem Statement

<div class="header"><div class="title">B. Тройка</div><div class="time-limit"><div class="property-title">ограничение по времени на тест</div>1 секунда</div><div class="memory-limit"><div class="property-title">ограничение по памяти на тест</div>256 мегабайт</div><div class="input-file input-standard"><div class="property-title">ввод</div>стандартный ввод</div><div class="output-file output-standard"><div class="property-title">вывод</div>стандартный вывод</div></div><div><p>Вам задан массив $$$a$$$ из $$$n$$$ элементов. Найдите любое число, которое встречается в этом массиве хотя бы три раза, или выведите <span class="tex-font-style-tt">-1</span>, если таких чисел нет.</p></div><div class="input-specification"><div class="section-title">Входные данные</div><p>В первой строке задано целое число $$$t$$$ ($$$1 \leq t \leq 10^4$$$) — количество наборов входных данных.</p><p>Первая строка набора входных данных содержит одно целое число $$$n$$$ ($$$1 \leq n \leq 2\cdot10^5$$$) — количество элементов в массиве.</p><p>Вторая строка набора входных данных содержит $$$n$$$ целых чисел $$$a_1, a_2, \dots, a_n$$$ ($$$1 \leq a_i \leq n$$$) — элементы массива.</p><p>Гарантируется, что сумма $$$n$$$ по всем наборам входных данных не превосходит $$$2\cdot10^5$$$.</p></div><div class="output-specification"><div class="section-title">Выходные данные</div><p>Для каждого набора входных данных выведите любое целое число, которое встречается в массиве хотя бы три раза, или <span class="tex-font-style-tt">-1</span>, если такого числа нет.</p></div><div class="sample-tests"><div class="section-title">Пример</div><div class="sample-test"><div class="input"><div class="title">Входные данные<div title="Скопировать" data-clipboard-target="#id0027127972923861454" id="id00610899304107728" class="input-output-copier">Скопировать</div></div><pre data-content="7
1
1
3
2 2 2
7
2 2 3 3 4 2 2
8
1 4 3 4 3 2 4 1
9
1 1 1 2 2 2 3 3 3
5
1 5 2 4 3
4
4 4 4 4
" id="id0027127972923861454"><div class="test-example-line test-example-line-even test-example-line-0">7</div><div class="test-example-line test-example-line-odd test-example-line-1">1</div><div class="test-example-line test-example-line-odd test-example-line-1">1</div><div class="test-example-line test-example-line-even test-example-line-2">3</div><div class="test-example-line test-example-line-even test-example-line-2">2 2 2</div><div class="test-example-line test-example-line-odd test-example-line-3">7</div><div class="test-example-line test-example-line-odd test-example-line-3">2 2 3 3 4 2 2</div><div class="test-example-line test-example-line-even test-example-line-4">8</div><div class="test-example-line test-example-line-even test-example-line-4">1 4 3 4 3 2 4 1</div><div class="test-example-line test-example-line-odd test-example-line-5">9</div><div class="test-example-line test-example-line-odd test-example-line-5">1 1 1 2 2 2 3 3 3</div><div class="test-example-line test-example-line-even test-example-line-6">5</div><div class="test-example-line test-example-line-even test-example-line-6">1 5 2 4 3</div><div class="test-example-line test-example-line-odd test-example-line-7">4</div><div class="test-example-line test-example-line-odd test-example-line-7">4 4 4 4</div></pre></div><div class="output"><div class="title">Выходные данные<div title="Скопировать" data-clipboard-target="#id006458615897956145" id="id007602555511286403" class="input-output-copier">Скопировать</div></div><pre id="id006458615897956145">-1
2
2
4
3
-1
4
</pre></div></div></div><div class="note"><div class="section-title">Примечание</div><p>В первом наборе входных данных в массиве всего один элемент, поэтому не существует числа, которое встречается хотя бы три раза. Следовательно, ответ равен <span class="tex-font-style-tt">-1</span>.</p><p>Во втором наборе входных данных все три элемента массива равны $$$2$$$, поэтому $$$2$$$ встречается трижды. Следовательно, в качестве ответа надо вывести $$$2$$$.</p><p>В третьем наборе входных данных $$$2$$$ встречается четыре раза, поэтому $$$2$$$ — ответ.</p><p>В четвертом наборе входных данных $$$4$$$ встречается три раза, поэтому $$$4$$$ — ответ.</p><p>В пятом наборе входных данных каждое из чисел $$$1$$$, $$$2$$$ и $$$3$$$ встречается хотя бы три раза, поэтому любое из них может быть ответом.</p><p>В шестом наборе входных данных все элементы массива различны, поэтому ни одно число не встречается хотя бы три раза, и ответ равен <span class="tex-font-style-tt">-1</span>.</p></div>