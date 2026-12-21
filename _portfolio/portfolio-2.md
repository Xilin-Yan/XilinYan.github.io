---
title: "Applied Math Knowledge Manager"
collection: portfolio
order: 5
github: "https://github.com/Xilin-Yan/applied-math-knowledge-manager"
demo: "/assets/applied-math.html"
excerpt: "An interactive parabola challenge, 26 searchable math topics, and short quizzes for middle school students."
---

[Try the interactive demo]({{ page.demo | relative_url }}) · [Code on GitHub]({{ page.github }}) · [Original user guide]({{ page.github }}/blob/main/docs/original-guide.md)

## How far can a point get from a line?

Move point *P* along a parabola and watch how its perpendicular distance to line *AD* changes. Once you have a guess for the maximum, choose an answer to see how completing the square gives the exact value.

<a href="{{ page.demo | relative_url }}"><img src="{{ '/assets/parabola.svg' | relative_url }}" width="440" style="display:block;max-width:100%;height:auto;margin:auto;background:#fcfbf7" alt="Try the parabola challenge. The segment PH meets line AD at a right angle."></a>

## From WeChat to the web

I co-designed and co-developed the original WeChat Mini Program to help middle school students look up a rule and practice it. I worked on matching search queries to formulas and learning materials. I hold the [copyright to the original software]({{ page.github }}/blob/main/COPYRIGHT).

The English web edition recreates selected activities in JavaScript. Students can [browse 26 topics]({{ page.demo | relative_url }}#topics/All), read worked examples, and [try a five-question quiz]({{ page.demo | relative_url }}#practice). Progress is saved in the browser when local storage is available.

The [translated Vue archive]({{ page.github }}/blob/main/docs/README.md) documents the original interface and explains which parts of the source listing are available.
