# Build-related commands
Run from project root directory:
1. `mvn clean install -f root.xml` - install root.xml artifact to local Maven repository (usually `~/.m2/repository/` directory).
2. `mvn clean install -f version.xml`
3. `mvn clean install -f build.xml`
4. `mvn clean test -f ratmex/pom.xml -P unitTest` - run unit tests, results are in `ratmex/target/surefire-reports` directory.
4. `mvn clean test -f ratmex/pom.xml -P concurrencyTest` - run concurrency tests (takes noticeable time).
5. `mvn clean install -f ratmex/pom.xml -P doc` - build RatMeX, generate Javadocs, install these artifacts to local Maven repository. Consider modifying value of `Constants.EXCLUDE_ASSERTIONS_FROM_BYTECODE` to true before building production-ready artifacts.
6. `mvn clean test -f performance-tests/pom.xml -P performanceTest -Dstincmale.ratmex.performance.dryRun=false` - run performance tests (takes a lot of time), results are in `performance-tests/target/ratmex-performance`. Consider using `-Dstincmale.ratmex.performance.dryRun=true` for dry runs. Take a look at `JmhOptions` to see/modify settings for performance tests. Note that this command also tries to generate result charts if run in headfull JRE (i.e. with UI capabilities).
7. 