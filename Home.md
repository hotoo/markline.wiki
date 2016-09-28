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
* [Gantt Chart Specification Sheet](http://docs.fusioncharts.com/flex/charts/Contents/ChartSS/GanttXML.html)
* [How to Read A Gantt Chart](http://www.stdtime.com/blog/howtoarticles/read-gantt-chart.htm)

### Gantt Chart Tools

* [dhtmlxGantt](http://dhtmlx.com/docs/products/dhtmlxGantt/)
* [thegrubbsian/jquery.ganttView](https://github.com/thegrubbsian/jquery.ganttView)
* [Instagantt](http://www.instagantt.com/)
* http://www.longboo.com/ - ExtJS 干特图

## Users

- [hotoo/life](https://github.com/hotoo/life)
- [hotoo/samoyed](https://github.com/hotoo/samoyed)

## Reference

* [sbstjn/timesheet.js](https://github.com/sbstjn/timesheet.js)
* [cheeaun/life](https://github.com/cheeaun/life)