## Convent cheeaun/life data for markline

via sed:

```
sed 's/\([0-9]\{1,2\}\)\/\([0-9]\{1,2\}\)\/\([0-9]\{4\}\)/\3\/\2\/\1/g;s/\([0-9]\{1,2\}\)\/\([0-9]\{4\}\)/\2\/\1/g;s/\([0-9]\)\-\~/\1\-/g;s/\([0-9]\)\-/\1\~/g;s/ \~\([0-9]\)/ \1/g' life.md > newlife.md
```

via vim:

```viml
:e life.md
:%s/\(\d\{1,2\}\)\/\(\d\{1,2\}\)\/\(\d\{4\}\)/\3\/\2\/\1/g
:%s/\(\d\{1,2\}\)\/\(\d\{4\}\)/\2\/\1/g
:%s/\([0-9]\)\-\~/\1\-/g
:%s/\([0-9]\)\-/\1\~/g
:%s/ \~\([0-9]\)/ \1/g
:wq newlife.md
```

## Gantt Chart

* [What is a Gantt chart?](http://www.gantt.com/)
* [Creating Gantt Charts](http://www.gantt.com/creating-gantt-charts.htm)
* [Gantt chart - wikipedia](http://en.wikipedia.org/wiki/Gantt_chart)
* [thegrubbsian/jquery.ganttView](https://github.com/thegrubbsian/jquery.ganttView)