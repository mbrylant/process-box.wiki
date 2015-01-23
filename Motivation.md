## The Problem ##
While jBPM is no doubt powerful framework for efficient, extensible automation of processes and, in particular, robust automation asynchronous control flows, it does not offer satisfactory level of support for modern development processes, in particular test-driven development (specification first, code second).

Therefore, on projects implementing jBPM, higher than necessary efforts go into build/deploy cycles and rework. While rich tooling exists - such as [Arquillian](http://arquillian.org/) for in-container testing, [mailtrap.io](https://mailtrap.io/) for email testing, [SoapUI](http://www.soapui.org/) ([mock services](http://www.soapui.org/Getting-Started/mock-services.html)), [Apache Camel](http://camel.apache.org/) ([mock component](http://camel.apache.org/mock.html)) or [Red Hat JBoss Fuse](http://www.jboss.org/products/fuse/overview/) for stubbing Web Services, etc - the process behind is involved, requires build, deployment, container start, stop cycles across multiple components. Docker and [JRebel](http://zeroturnaround.com/software/jrebel/) can help, but just a little bit, and would require additional infrastructure and tooling - and in turn increase net complexity and effort - and will have licensing implications (JRebel is a commercial product).

## The Solution ##
In order to speed up implementation cycles, reduce the length of a quality feedback loop, improve overall quality and reduce downstream effort and waste. All that is a promise of TDD, and currently jBPM environment lacks robust capabilities to drive test-driven design and engineering.

## Success Criteria ##
* Enable test-first process model development
* Be easy to work with to intrinsically promote use, benefit the user
* Allow testing of the entire process flow
* Cater for the asynchronous nature of the engine and asynchronous behaviors of process activities
* Enable testing of human interactions
* Provide efficient dependency stubbing/mocking capabilities
* Provide rich toolbox to address various scenarios