News about DINA progress. Later these will be published on Vega also.

*More news expected after 2018-01-09*

# NB If you found this page: THIS STILL PRELIMINARY.

## 2017-12-07

**Happened during last month:**

New front-end developers Anton and Fredrik started working at NRM in early November. We started building **Collections manager module**, which will become the tool for museum employees to do core collection management and curatorial work. The biggest task has been setting up a new system for developing the module. In technical terms, we are using React and Redux on the frontend and using Java-based API and MySQL database on the backend. Thre's also an automated process for testing the system (to make suer there are no srious programming errors) and for deploying the new version to NRM's servers.

We have set up an "Alpha version" of the collection manager - this is meant for testing the system by anyone. New features and other changes we are making are published on the alpha version almost every day. Alpha is accessible at two addresses:

1) Mock version: https://alpha-cm-mock.dina-web.net/ - This uses mockup data and doesn't need username for logging in
2) Data version: https://alpha-cm.dina-web.net/ - This will allow saving test data to the database. Use username NNN  and password YYY to log in.

The Alpha version contains basic form for recording Mammal specimen data. It includes basic fields and some validation, and conncets to the database. The design of the form is still preliminary, and will change considerably during the next month.

There's also a very basic first version of a search form. Users are also able to change the language of the user interface between English and Swedish, thogh many Swedish translations are still missing.

** Next we are going to do**

The next sprint will continue until 2018-01-09 due to Christmas and New Year. After that we will get back to two-week sprints.

