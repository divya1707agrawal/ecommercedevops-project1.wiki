----BACK END PAGES----
In backend i made model classes,controllers,daos,daoimpls and pom.xml.
In model classes i made POJO class(plain old java object).In this classes i declared variables which are suited that class according to their corresponding table and generate getter setter methods.and attach to data base tables by @Table annotation.
In controllers made lots of functionality and give url.According to url method will called.we give url according to our requirement like if we want to id then give id also with url.And Use GET And POST method .In GET method data see in the url.
And In POST method data willn't see in the url.when our data is confidential we use post method like password.
In DAO classes-It is interfaces classes.In this we only define methods not declared.
In DAOImpl classes-It is implementation classes .These classes implements their corresponding DAO class.Means in this classes we implement(declare) method which are defined i the dao. It is necessary that all methods which are defined in dao,implement in daoimpl.
In POM.xml-In this xml file we add all dependencies which are necessary for pre defined classes.without dependency we can not use that classes or annotations like Table,componentscan,requestmapping etc.