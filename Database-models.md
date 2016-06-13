Data taken from the _pension_data_all_ table.
The primary key of that table is the combination of the next fields:
* managing_body
* report_year
* report_qurater (the column itself with a typo)
* fund
* instrument_id
* currency (?)

To create a Graphical representation of the models:

* Install [Graphviz](http://www.graphviz.org/)
* Generate a PDF by typing 'python manage.py graph_models pension | dot -Tpdf > ModelGraph.pdf'

[Graphical representation of the models]: https://cloud.githubusercontent.com/assets/7319659/16016410/959138ca-31a3-11e6-90f2-b2ee04b4e094.jpg

 ![alt text](https://cloud.githubusercontent.com/assets/7319659/16016410/959138ca-31a3-11e6-90f2-b2ee04b4e094.jpg "Graphical representation of the models")


