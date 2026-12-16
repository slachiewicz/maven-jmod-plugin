<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements. See the NOTICE file
distributed with this work for additional information
regarding copyright ownership. The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License. You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied. See the License for the
specific language governing permissions and limitations
under the License.
-->

# MJMOD-25 cross-module test helpers

[Issue #70](https://github.com/apache/maven-jmod-plugin/issues/70) describes
two JPMS modules. The consumer's tests import a helper from the producer's
tests. The [original attachment](https://issues.apache.org/jira/secure/attachment/12952411/mcompiler-364-test-case.zip)
was recovered. It imports `a.bar.MyAssert` in `b.bar.PersonTest`, but has
no test descriptors and no dependency on a tests artifact.

## Reproduction on Maven 3.9.16, Corretto 21.0.12 and macOS arm64

Use Maven Compiler 3.16.0, Maven Surefire 3.7.0, Maven JAR 3.5.0, and
`maven.compiler.release=17` in place of the old source and target settings.
Keep the JUnit version from the attachment. Run `mvn -B -ntp -X clean verify`
from the reactor root for each variant. For the JMOD variant, also set
`-Dmaven.repo.local=<isolated-repo>` and install the upstream snapshot in
that repository first.

| Variant | Exit | Observation |
| --- | --- | --- |
| Original JMOD packaging with JMOD 3.1.0-SNAPSHOT from upstream master | 1 | Consumer fails at main compile because the compiler does not put the producer JMOD on the module path. This is the separate #104 symptom. |
| Standard JAR packaging, JMOD extension removed | 1 | Main compilation passes. Consumer fails at test compilation because the helper is absent. |
| Standard JAR packaging with attached test JAR and same-name test descriptors | 1 | Consumer test compilation still cannot find `a.bar`. Debug output shows both producer artifacts on the module path, with the production JAR first. |
| Test sources patched into the producer's test-time module graph | 0 | Consumer test compilation passes and Surefire runs the one test successfully. |

To reproduce the third variant, add a producer `maven-jar-plugin:test-jar`
execution and a consumer test-scoped dependency on the producer of type
`test-jar`. Give the producer's test descriptor the name `myproject.world`,
with `requires org.junit.jupiter.api; exports a.bar;`. Use
`open module myproject.greetings` with `requires myproject.world;` and
`requires org.junit.jupiter.api;` for the consumer's test descriptor.

For the fourth variant, add these arguments to the consumer's
`default-testCompile` compiler arguments and to its Surefire `argLine`.
Add the final read edge only to Surefire. The patch file's module descriptor
does not replace the production descriptor.

```text
--patch-module myproject.world=../world/target/myproject.world-99.0-tests.jar
--add-exports myproject.world/a.bar=myproject.greetings
--add-reads myproject.world=org.junit.jupiter.api
```

Use a path anchored at the consumer module's basedir. The first patched
runtime run without the read edge failed with `IllegalAccessError` when the
test helper called JUnit. Adding the edge made that runtime test pass.

## Maintainer recommendation

Treat the duplicate module identity and test helper visibility as JPMS
test configuration. The failure reproduces with plain JARs and without
any JMOD goal. A separate named test helper artifact avoids the identity
collision. An explicit test-time patch also works for users who must keep
the helper alongside producer tests. If Maven should infer such a patch
from a test dependency, track that behavior with Maven Compiler and
Surefire. The original transfer to JMOD discussed compiler handling of JMOD
inputs, which #104 covers separately. [MCOMPILER-341](https://issues.apache.org/jira/browse/MCOMPILER-341)
covers test descriptors. Maven Compiler 4 documents
[`module-info-patch.maven`](https://maven.apache.org/plugins/maven-compiler-plugin-4.x/module-info-patch.html)
for test-specific changes to the module graph.
