This Project contains three apps:

* myapp (generic_form1)
* xadmin
* myadmin

-----------------------

## myapp

This is the app for generating form and it is the main app generate by django project. The data collection and processing are all in this app.

### Model

There are 4 class in the models.py, indicating there are 4 corresponding tables in the database. They are:

* Category -> for Categorizing questions
* Question -> for storing question contents
* Options -> to store options for questions whose type are select, checkbox and etc.
* Form_data -> to store submitted form data

By design, category_id is FK to Question, question_id is FK to Options. This beautify the query to query data in Form_data.

### Views

This file only contains the function to submit the form content and to render the view from the template. It involves in iterating the original application/json data given by the form and re-organize the data in the data format in Form_data.

### Template

This file is the template of the form. Syntax of this kind of dynamic webpage can be learned via this file. The mechanism is to load the data provided by the get() function in the Views form the data of model and render the data to the dynamic page.

### Reference
[crispy form:](https://github.com/django-crispy-forms/django-crispy-forms)
It is a django app to generate form faster and easier.

-----------------------

## xadmin

It is used to modify content in the database. It is the modification of the admin app of xadmin. It allows modifying database component without really writing raw SQL or using GUI application. It also contains the log of database modification.

-----------------------

## myadmin

It contains the data panel and detail data page. 

### data panel

It use highchart.js and jQuery datatables to do data visulaization. Though currently the datatable columns are static and it should be dynamically changed with the change of Form_data and Question. Detail data is written in another template, where xhtml2pdf, which is a base component of ReportLab is imported
to export this page to pdf.
