# Welcome to the GeneticAnalysisDSL wiki!
This project is a Java project made using the framework for DSL development Xtext.
This project is made by five sub-projects:

1. ASDesign_It3: This project contains the abstract syntax metamodel of the DSL in .ecore, the corresponding diagram, the corresponding genmodel and the code generated automatically from all these models.

2. diagnosis.it3.mydsl: This project contains the Xtext grammar that describes the concrete syntax, the methods that check for the semantic restrictions, as well as all the Xtend classes that specify the generator transformation rules.

3. diagnosis.it3.mydsl.tests: This project contains the Junit Tests that check the generator.

4. diagnosis.it3.mydsl.ui: This project is generated automatically by Xtext

5. diagnosis.it3.mydsl.sdk: This project is generated automatically by Xtext


In order to deploy the DSL you must follow the following steps:

1. Re-build all projects.

2. Click in any of the diagnosis.it3.mydsl projects and select Run As

3. Configure the execution with the following parameters:

- Run As Eclipse Application
- Program arguments: -os ${target.os} -ws ${target.ws} -arch ${target.arch} -nl ${target.nl} -consoleLog
- VM arguments: -Dosgi.requiredJavaVersion=1.6 -Xms40m -XX:MaxPermSize=128m -Xmx512m



