---
layout: blog-detail
post-type: blog
by: Bill Venners and Sébastien Doeraene
title: "How Scala Evolves"
---

<div style="float: right; margin: 0 0 1em 1.5em;">
<a href="https://www.artima.com/shop/programming_in_scala_6ed"><img style="width: 185px; margin-right: 10px;" src="{{ site.baseurl }}/resources/img/blog/2027-01-05-advanced-prog-in-scala-foreword/pins6edCover185x240.png" alt="Programming in Scala, Sixth Edition cover"></a>
<a href="https://www.artima.com/shop/advanced_programming_in_scala_6ed"><img style="width: 185px;" src="{{ site.baseurl }}/resources/img/blog/2027-01-05-advanced-prog-in-scala-foreword/advPins6edCover185x240.png" alt="Advanced Programming in Scala cover"></a>
</div>

In October, in time for Scala Days in Berlin, we released the sixth editions of *Programming in Scala* by Martin Odersky, Lex Spoon, Bill Venners, and Frank Sommers, and its companion volume, *Advanced Programming in Scala*, as ebooks. The print editions of both books are now available.

The new foreword to *Advanced Programming in Scala* was written by Sébastien Doeraene, the creator of Scala.js and a longtime member of both the Scala core team and the Scala Improvement Process (SIP) committee. Sébastien gives us a glimpse into the world of the people who design Scala: the challenges they face, the principles that guide their decisions, and the role the broader Scala community plays in shaping the language’s future. We thought his insights deserved a wider audience, so we are reprinting his foreword here in full.

## Foreword to *Advanced Programming in Scala*

As developers, we like to think that we are experts in the one or two programming languages that we regularly use. After thirteen years on the Scala compiler team, I do not think *anyone* knows everything there is to know about any non-toy language. There are a few things I would claim expertise in: the design of libraries with strong backward compatibility guarantees, or the use of abstract type members and path-dependent types to avoid casts in open hierarchies. Many more aspects of Scala are a mystery to me: the details of type inference, manipulating `scala.compiletime.ops`, designing a web application or data pipeline, and using effects libraries, to name a few.

Scala contains a number of features not seen in more conventional languages. Sometimes, we play catch-up: years after Kotlin was released, we still have not shipped null safety. Often, though, we take risks and develop new, bold ideas. Some of them fail. Others eventually become the blueprint for other languages to follow. As a result, there is always some feature in Scala you have never used.

This observation extends to the language designers themselves. In the Scala Improvement Process (SIP) committee, we make decisions on new features that we have not used ourselves. We can always evaluate whether they are sound and well designed, but will they be *useful*? Compiler engineers have a fairly narrow view of how their own language gets used. We tend to design features that address problems we see in the compiler codebase, because that is our day-to-day playground. The SIP committee offsets this bias with a balanced mix of compiler engineers, teachers, and industry practitioners. For features to be generally useful, though, it is important to listen to the broader community of language users. We must identify recurring programming patterns in the questions and discussions happening online.

Users also communicate their difficulties and propose ideas of their own. Better rules for strict equality with pattern matching, `for` comprehension improvements, multi-source `extension` overloads, and even trailing commas were never on the compiler team's radar. Both the struggles and the proposed solutions came from the community. These features may not be revolutionary, but they materially improve the "gameplay" of using Scala every day.

Wherever ideas for evolving the language come from, we strive to keep Scala a consistent and tightly knit language. Introducing null safety into Scala is a striking example of this mindset. Null safety has been solved before, notably in Kotlin and TypeScript. As we integrate it into Scala, we want to weave it into the existing core in a principled way. This is why null safety builds on union types, instead of being a dedicated feature almost orthogonal to the rest of the type system. A unique consequence is that `null` reclaims a place among well-behaved values, rather than being singled out.

Looking further ahead, capture checking is the boldest upcoming evolution. As we raise the level of abstraction of our programs, guaranteeing more general properties about program behavior becomes increasingly important. Capture checking integrates the notion of capabilities into our type system, in a way that composes and builds on Scala's contextual abstractions. It is Scala's next step in shaping the future of programming.

The book you are about to read is a reflection of Scala's design principles. You will learn about many features that are unique to Scala, or at least have an unusual flavor in this language. Each chapter starts with an exposition of typical design issues, followed by an in-depth explanation of the features that solve them. You might never use some of these features. Knowing that they exist, though, you will be able to recognize the problems they solve when you encounter them.

Reading this book will not make you a Scala expert—no such person exists. Instead, it will give you the context and references you need to reach for the right tool when the situation calls for it.

*Sébastien Doeraene*<br>
*Lausanne, Switzerland*<br>
*October 11, 2026*

## About the books

[*Programming in Scala*, Sixth Edition](https://www.artima.com/shop/programming_in_scala_6ed) and [*Advanced Programming in Scala*, Sixth Edition](https://www.artima.com/shop/advanced_programming_in_scala_6ed), are both available from Artima in print and ebook formats. *Programming in Scala* provides a thorough grounding in Scala 3; *Advanced Programming in Scala* explores its more sophisticated features, the design problems they address, and when and how to put them to use.


