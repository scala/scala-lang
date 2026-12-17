---
category: release
permalink: /news/3.9.1/
title: "Scala 3.9.1 LTS is now available!"
by: Tomasz Godzik, VirtusLab
---

Scala 3.9.1 LTS is now available!

This patch release backports most of the bugfixes and some of the improvements
introduced in Scala 3.10.x line. All of the backported changes were proven to
not break either binary or source compatibility, by testing over 1700 projects
in the
[Scala 3 Open Community Build](https://github.com/VirtusLab/community-build3).

With 3.9.1 we have also backported most of the experimental features introduced
in Scala 3.10, however these will not be made non experimental within the 3.9.x
series.

# Notable changes

- **Experimental** Inline Traits & Specialized Traits
  [#26156](https://github.com/scala/scala3/pull/26156)
- Add support for `//> using dep` directives in the REPL (along with trailing
  code) [#26507](https://github.com/scala/scala3/pull/26507)
- Add support for `\s` space escape
  [#26515](https://github.com/scala/scala3/pull/26515)
- Scaladoc: interactive toggle for capture checking content
  [#26877](https://github.com/scala/scala3/pull/26877)
- Bump Scala CLI to 1.19.0 (was 1.16.0)
  [#27591](https://github.com/scala/scala3/pull/27591)
- **Experimental** Permit variance in specialized traits
  [#27581](https://github.com/scala/scala3/pull/27581)
- **Experimental** Implement SIP-77: Method Block End Markers
  [#24251](https://github.com/scala/scala3/pull/24251)
- **Experimental** Implement relaxed null checks under strictEquality (SIP-79)
  [#26420](https://github.com/scala/scala3/pull/26420)

For a full list of changes and contributor credits, please refer to the
[release notes](https://github.com/scala/scala3/releases/tag/3.9.1).

## Scala LTS Release Notice

The next planned LTS 3.9 release will include updates introduced until last
Scala 3.11.x before 3.12. We'll continue to backport eligible bug fixes and
improvements from the Scala Next series for at least 3 years after the release
of 3.9.0.

| Scala 3.x |    End of service |
| --------: | ----------------: |
|     3.3.x |          2027 Sep |
|     3.9.x | 2029 Sep or later |
|    3.11.x |      Until 3.12.x |

---

## Credits

This release was made possible by the joint work of
[EPFL](https://www.epfl.ch/), [VirtusLab](https://virtuslab.com/expertise/scala)
and the [Scala Center](https://scala.epfl.ch/), together with the wider Scala
community. Thank you to everyone who contributed.

<p style="margin-bottom: 4px; line-height: 0;"><a href="https://virtuslab.com/expertise/scala"><img src="{{ site.baseurl }}/resources/img/orgs/virtuslab-logo.png" alt="VirtusLab" style="height: 64px; width: auto; margin: 0;"></a></p>

**About VirtusLab**

VirtusLab is a software engineering company and a long-term core contributor to
the Scala ecosystem. Its engineers help maintain the Scala 2 and Scala 3
compilers, manage their releases, and build key tools including Scala CLI, the
Metals language server and the Open Community Build. Learn more at
[virtuslab.com/expertise/scala](https://virtuslab.com/expertise/scala).

<p style="margin-top: 10px; margin-bottom: 4px; line-height: 0;"><a href="https://www.epfl.ch/"><img src="{{ site.baseurl }}/resources/img/epfl-logo.svg" alt="EPFL" style="height: 48px; width: auto; margin: 0 2.5em 0 0; vertical-align: middle;"></a><a href="https://scala.epfl.ch/"><img src="{{ site.baseurl }}/resources/img/orgs/scala-center-logo.png" alt="Scala Center" style="height: 48px; width: auto; margin: 0; vertical-align: middle;"></a></p>

**About EPFL and the Scala Center**

Scala was created at EPFL in Lausanne, Switzerland, by Martin Odersky's research
group, LAMP. LAMP still leads much of the language's design and compiler
research. The Scala Center, a not-for-profit centre at EPFL, supports Scala's
open-source ecosystem, tooling and education. Learn more at
[scala.epfl.ch](https://scala.epfl.ch).
