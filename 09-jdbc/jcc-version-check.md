# Checking the JDK and JCC Driver Versions

```
java.version.check.md

$ ./java -version
$ ./java com.ibm.db2.jcc.DB2Jcc -version
$ ./java com.ibm.db2.jcc.DB2Jcc -configuration

(v11590@host1) ~/sqllib/java/jdk64/bin
$ ./java -fullversion
java full version JRE 1.8.0 IBM Linux build 8.0.8.6 - pxa6480sr8fp6-20230601_01(SR8 FP6)
(v11590@host1) ~/sqllib/java/jdk64/bin
$ ./java -version
java version "1.8.0_371"
Java(TM) SE Runtime Environment (build 8.0.8.6 - pxa6480sr8fp6-20230601_01(SR8 FP6))
IBM J9 VM (build 2.9, JRE 1.8.0 Linux amd64-64-Bit Compressed References 20230529_51985 (JIT enabled, AOT enabled)
OpenJ9   - 884d27c
OMR      - ce9522f
IBM      - b7435ac)
JCL - 20230329_01 based on Oracle jdk8u371-b11
(v11590@host1) ~/sqllib/java/jdk64/bin
$ ./java com.ibm.db2.jcc.DB2Jcc -version
IBM Data Server Driver for JDBC and SQLJ 4.33.31
(v11590@host1) ~/sqllib/java/jdk64/bin
$ ./java com.ibm.db2.jcc.DB2Jcc -configuration
[jcc] BEGIN TRACE_DRIVER_CONFIGURATION
[jcc] Driver: IBM Data Server Driver for JDBC and SQLJ 4.33.31
[jcc] Compatible JRE versions: { 1.6, 1.7, 1.8 }
[jcc] Target server licensing restrictions: { z/OS: enabled; SQLDS: enabled; iSeries: enabled; DB2 for Unix/Windows: enabled; Cloudscape: enabled; Informix: enabled }
[jcc] License editions: { O: not found; ZS: not found; IS: not found; AS: not found; EE: not found; PE: not found; ASA: not found }
[jcc] Range checking enabled: true
[jcc] Bug check level: 0xff
[jcc] Default fetch size: 64
[jcc] Default isolation: 2
[jcc] Collect performance statistics: false
[jcc] Detected local client host: host1.example.com/x.x.x.x
[jcc] Access to package sun.io is permitted by security manager.
[jcc] JDBC 1 system property jdbc.drivers = null
[jcc] Java Runtime Environment version 1.8.0_371
[jcc] Java Runtime Environment vendor = IBM Corporation
[jcc] Java vendor URL = http://www.ibm.com
[jcc] Java installation directory = /opt/ibm/db2/V11.5.9.0/java/jdk64/jre
[jcc] Java Virtual Machine specification version = 1.8
[jcc] Java Virtual Machine specification vendor = Oracle Corporation
[jcc] Java Virtual Machine specification name = Java Virtual Machine Specification
[jcc] Java Virtual Machine implementation version = 2.9
[jcc] Java Virtual Machine implementation vendor = IBM Corporation
[jcc] Java Virtual Machine implementation name = IBM J9 VM
[jcc] Java Runtime Environment specification version = 1.8
[jcc] Java Runtime Environment specification vendor = Oracle Corporation
[jcc] Java Runtime Environment specification name = Java Platform API Specification
[jcc] Java class format version number = 52.0
[jcc] Java class path = /home/v11590/sqllib/java/db2java.zip:/home/v11590/sqllib/java/sqlj4.zip:/home/v11590/sqllib/function:/home/v11590/sqllib/java/db2jcc_license_cu.jar:/home/v11590/sqllib/tools/clpplus.jar:/home/v11590/sqllib/tools/jline-0.9.93.jar:/home/v11590/sqllib/java/db2jcc4.jar:/home/v11590/sqllib/java/db2jcc_license_cisuz.jar:.
[jcc] Java native library path = /opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64/compressedrefs:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64:/home/v11590/sqllib/lib64:/home/v11590/sqllib/lib64/gskit:/home/v11590/sqllib/lib32:/usr/lib64:/usr/lib
[jcc] Path of extension directory or directories = /opt/ibm/db2/V11.5.9.0/java/jdk64/jre/fips140-2/lib/ext:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ext
[jcc] Operating system name = Linux
[jcc] Operating system architecture = amd64
[jcc] Operating system version = 5.14.0-570.62.1.el9_6.x86_64
[jcc] File separator ("/" on UNIX) = /
[jcc] Path separator (":" on UNIX) = :
[jcc] User's account name = v11590
[jcc] User's home directory = /home/v11590
[jcc] User's current working directory = /opt/ibm/db2/V11.5.9.0/java/jdk64/bin
[jcc] JCC outputDirectory = /tmp
[jcc] JCC jar path :file:/opt/ibm/db2/V11.5.9.0/java/db2jcc4.jar
[jcc] Using global configuration settings:
[jcc]   maxTransportObjects = 1000
[jcc] Dumping all system properties: { java.vendor=IBM Corporation, sun.java.launcher=SUN_STANDARD, os.name=Linux, sun.boot.class.path=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64/compressedrefs/jclSC180/vm.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/se-service.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/math.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmorb.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmorbapi.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmcfw.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmpkcs.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmcertpathfw.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmjgssfw.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmjssefw.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmsaslfw.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmjcefw.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmjgssprovider.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmjsseprovider2.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ibmcertpathprovider.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/xmldsigfw.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/xml.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/charsets.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/resources.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/rt.jar:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/dataaccess.jar, java.vm.specification.vendor=Oracle Corporation, java.runtime.version=8.0.8.6 - pxa6480sr8fp6-20230601_01(SR8 FP6), user.name=v11590, java.compiler=j9jit29, os.encoding=UTF-8, com.ibm.util.extralibs.properties=, com.ibm.jcl.checkClassPath=, user.language=en, com.ibm.oti.vm.bootstrap.library.path=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64/compressedrefs:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64, sun.boot.library.path=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64/compressedrefs:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64, java.version=1.8.0_371, user.timezone=America/Los_Angeles, com.ibm.system.agent.path=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64, sun.arch.data.model=64, com.ibm.zero.version=2, java.endorsed.dirs=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/endorsed, com.ibm.oti.vm.library.version=29, sun.jnu.encoding=UTF-8, file.encoding.pkg=sun.io, file.separator=/, java.specification.name=Java Platform API Specification, java.class.version=52.0, user.country=US, java.home=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre, java.vm.info=JRE 1.8.0 Linux amd64-64-Bit Compressed References 20230529_51985 (JIT enabled, AOT enabled)
OpenJ9   - 884d27c
OMR      - ce9522f
IBM      - b7435ac, os.version=5.14.0-570.62.1.el9_6.x86_64, java.awt.fonts=, path.separator=:, java.vm.version=2.9, com.ibm.fips.mode=140-2, user.variant=, java.awt.printerjob=sun.print.PSPrinterJob, sun.io.unicode.encoding=UnicodeLittle, java.specification.maintenance.version=4, awt.toolkit=sun.awt.X11.XToolkit, java.lang.stringBuffer.growAggressively=false, ibm.signalhandling.sigint=true, user.home=/home/v11590, com.ibm.cpu.endian=little, java.specification.vendor=Oracle Corporation, ibm.signalhandling.sigchain=true, java.library.path=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64/compressedrefs:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/amd64:/home/v11590/sqllib/lib64:/home/v11590/sqllib/lib64/gskit:/home/v11590/sqllib/lib32:/usr/lib64:/usr/lib, java.vendor.url=http://www.ibm.com, java.vm.vendor=IBM Corporation, java.fullversion=8.0.8.6 - pxa6480sr8fp6-20230601_01(SR8 FP6)
JRE 1.8.0 Linux amd64-64-Bit Compressed References 20230529_51985 (JIT enabled, AOT enabled)
OpenJ9   - 884d27c
OMR      - ce9522f
IBM      - b7435ac, java.runtime.name=Java(TM) SE Runtime Environment, , java.class.path=/home/v11590/sqllib/java/db2java.zip:/home/v11590/sqllib/java/sqlj4.zip:/home/v11590/sqllib/function:/home/v11590/sqllib/java/db2jcc_license_cu.jar:/home/v11590/sqllib/tools/clpplus.jar:/home/v11590/sqllib/tools/jline-0.9.93.jar:/home/v11590/sqllib/java/db2jcc4.jar:/home/v11590/sqllib/java/db2jcc_license_cisuz.jar:., java.vm.specification.name=Java Virtual Machine Specification, sun.java.launcher.pid=894734, java.vm.specification.version=1.8, sun.cpu.endian=little, java.io.tmpdir=/tmp, ibm.system.encoding=UTF-8, os.arch=amd64, java.awt.graphicsenv=sun.awt.X11GraphicsEnvironment, ibm.signalhandling.rs=false, java.ext.dirs=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/fips140-2/lib/ext:/opt/ibm/db2/V11.5.9.0/java/jdk64/jre/lib/ext, user.dir=/opt/ibm/db2/V11.5.9.0/java/jdk64/bin, line.separator=\n, java.vm.name=IBM J9 VM, com.ibm.oti.shared.enabled=false, com.ibm.fips.home=/opt/ibm/db2/V11.5.9.0/java/jdk64/jre, com.ibm.vm.bitmode=64, file.encoding=UTF-8, java.specification.version=1.8, com.ibm.oti.configuration=scar }
[jcc] Dumping all file properties: {  }
[jcc] END TRACE_DRIVER_CONFIGURATION

```
