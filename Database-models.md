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

