---
category: release
permalink: /news/3.3.10/
title: "Scala 3.3.10 LTS is now available!"
by: Tomasz Godzik, VirtusLab
---

Scala 3.3.10 LTS is now available!

This patch release backports some of the bugfixes and improvements introduced in
Scala 3.10.x series. All of the backported changes were proven to not break
either binary or source compatibility, by testing over 1300 projects in the
[Scala 3 Open Community Build](https://github.com/VirtusLab/community-build3).

# Notable changes

- Add support for `\s` space escape
  [#26515](https://github.com/scala/scala3/pull/26515)
- Support for JDK 27 and 28
  [#1745](https://github.com/scala/scala3-lts/pull/1745)
- Warn on dubious negative Long/Float/Double literal syntax
  [#26725](https://github.com/scala/scala3/pull/26725)
- Improvements to the presentation compiler to dramatically reduce the amount of
  memory used when using sourcepath mode with Metals 2
  [#26725](https://github.com/scala/scala3/pull/26725)

For a full list of changes and contributor credits, please refer to the
[release notes](https://github.com/scala/scala3/releases/tag/3.3.10).

## Scala LTS Release Notice

The next planned LTS 3.3 release will include updates introduced until last
Scala 3.11.x before 3.12. We'll continue to backport eligible bug fixes and
improvements from the Scala Next series. Because the next LTS 3.9.0 has now been
released, we will continue to support the 3.3.x series until September 2027.

| Scala 3.x |    End of service |
| --------: | ----------------: |
|     3.3.x |          2027 Sep |
|     3.9.x | 2029 Sep or later |
|    3.10.x |      Until 3.11.x |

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
