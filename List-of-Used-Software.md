# List of Used Software

The software is based on the open-source modeling and simulation framework [JAMES II](http://jamesii.org), which is available under a custom open-source license.

Matrix calculations are provided by [Colt](http://acs.lbl.gov/software/colt), a free Java library developed at CERN. Colt relies on [concurrency utilities](http://gee.cs.oswego.edu/dl) which are in the public domain.

The JGrid component of [Jeppers](http://jeppers.sourceforge.net), which provides a tabular grid for data input in the GUI, is available under a LGPL 2.1 license.

[JGoodies Forms and JGoodies Looks](http://www.jgoodies.com) are used to layout form elements in the GUI and adapt the overall Look\&Feel. They are available under a BSD license.

[JMathPlot](https://github.com/yannrichet/jmathplot) is used to show data plots. It is available under a BSD license.

[Freemarker](https://freemarker.apache.org/), a template engine, is used to generate the result report files. It is available under a 'BSD-ish' license.

[Hibernate](http://www.hibernate.org), an open-source O/R mapper for Java, is used to store both model data and results. It is available under an LGPL 2.1 license. Hibernate relies on the following software packages, which we distribute as well (to allow an easy installation):

  - the [Antlr](https://www.antlr.org) parser generator, which is in the public domain
  - the collections and logging libraries from [Apache commons](https://commons.apache.org), both available under Apache 2.0 License
  - [dom4j](https://dom4j.github.io/), an open source library available under a custom license
  - the [Java transaction API (JTA) specification](https://www.oracle.com/java/technologies/jta.html), available under a custom open-source license
  - [ehcache](http://www.ehcache.org), available under Apache 2.0 license
  - the [code generator library](https://github.com/cglib/cglib) (cglib), available under Apache 1.1 license
  - the [asm bytecode analysis and manipulation framework](https://asm.ow2.org), available under a BSD license

To allow an easy installation of the software, we also re-distribute two [JDBC](https://www.oracle.com/technetwork/java/javase/jdbc) drivers that we tested to work with the P3J:

  - the [MySQL connector for Java](https://dev.mysql.com/downloads/connector/j), available under a GPL license (more details here: https://www.mysql.com/about/legal/licensing/foss-exception)
  - [HyperSQL](http://hsqldb.org), available under a custom open-source license

The icons used are from the [Eclipse project](http://www.eclipse.org) and are licensed under the Eclipse Public License.

More details can be found in the file [`NOTICE.txt`](https://github.com/christina-bohk-ewald/p3j/blob/master/release_files/NOTICE.txt). The licenses of the used software packages can be found at [`release_files/libs/licenses`](https://github.com/christina-bohk-ewald/p3j/tree/master/release_files/libs/licenses), or at `libs/licenses` in the released package.