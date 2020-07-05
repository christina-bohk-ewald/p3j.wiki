= List of Used Software =

The software is based on the open-source modeling and simulation framework [[http://jamesii.org|JAMES II]], which is available under a custom open-source license. 

Matrix calculations are provided by [[http://acs.lbl.gov/software/colt|Colt]], a free Java library developed at CERN. 
Colt relies on [[http://gee.cs.oswego.edu/dl|concurrency utilities]] which are in the public domain.

The JGrid component of [[http://jeppers.sourceforge.net|Jeppers]], which provides a tabular grid for data input in the GUI, is available under a LGPL 2.1 license. 

[[http://www.jgoodies.com|JGoodies Forms and JGoodies Looks]] are used to layout form elements in the GUI and adapt the overall Look&Feel. They are available under a BSD license.

[[http://code.google.com/p/jmathplot|JMathPlot]] is used to show data plots. It is available under a BSD license.

[[http://freemarker.org|Freemarker]], a template engine, is used to
generate the result report files. It is available under a 'BSD-ish' license.

[[http://www.hibernate.org|Hibernate]], an open-source O/R mapper for Java, is used to store both model data and results. It is available under an LGPL 2.1 license. 
Hibernate relies on the following software packages, which we distribute as well (to allow an easy installation):
* the [[http://www.antlr.org|Antlr]] parser generator, which is in the public domain
* the collections and logging libraries from [[http://commons.apache.org|Apache commons]], both available under Apache 2.0 License
* [[http://dom4j.sourceforge.net|dom4j]], an open source library available under a custom license
* the [[http://java.sun.com/products/jta|Java transaction API (JTA) specification]], available under a custom open-source license
* [[http://www.ehcache.org|ehcache]], available under Apache 2.0 license
* the [[http://cglib.sourceforge.net|code generator library]] (cglib), available under Apache 1.1 license
* the [[http://asm.ow2.org|asm bytecode analysis and manipulation framework]], available under a BSD license

To allow an easy installation of the software, we also re-distribute two [[http://www.oracle.com/technetwork/java/javase/jdbc|JDBC]] drivers that we tested to work with the P3J:
* the [[http://dev.mysql.com/downloads/connector/j|MySQL connector for Java]], available under a GPL license (more details here: http://www.mysql.com/about/legal/licensing/foss-exception)
* [[http://hsqldb.org|HyperSQL]], available under a custom open-source license

The icons used are from the [[http://www.eclipse.org|Eclipse project]] and are licensed under the Eclipse Public License.

More details can be found in the file {{{NOTICE.txt}}} in the {{{release_files}}} directory of the repository. The licenses of the used software packages can be found at {{{release_files/libs/licenses}}} in the repository, or at {{{libs/licenses}}} in the released package.