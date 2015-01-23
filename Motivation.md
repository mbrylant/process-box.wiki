While jBPM is no doubt powerful framework for efficient, extensible automation of processes and, in particular, robust automation asynchronous control flows, it does not offer satisfactory level of support for modern development processes, in particular test-driven development (specification first, code second).

Therefore, on projects implementing jBPM, higher than necessary efforts go into build/deploy cycles and rework. While rich tooling exists - such as [Arquillian](http://arquillian.org/) for in-container testing, [mailtrap.io](https://mailtrap.io/) for email testing, [SoapUI](http://www.soapui.org/) ([mock services](http://www.soapui.org/Getting-Started/mock-services.html)), [Apache Camel](http://camel.apache.org/) ([mock component](http://camel.apache.org/mock.html)) or [Red Hat JBoss Fuse](http://www.jboss.org/products/fuse/overview/) for stubbing Web Services, etc - it is involved, requires 

# Objectives
* Enable Early Testing
* Testing of Process Flow
* Testing of Asynchronous Behaviors
..*
* Testing of Human Interactions
* Efficient Dependency Stubbing