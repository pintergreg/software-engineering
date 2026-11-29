---
title: Software Development Life Cycle
author: Gergő Pintér, PhD
date: gergo.pinter@uni-corvinus.hu
lang: en-US
title-slide-attributes:
    data-background-color: "#181d37"
    data-background-image: ../assets/by-sa.svg
    data-background-size: 125px
    data-background-position: 1.25rem calc(100% - 1.25rem)
slideNumber: "true"
showSlideNumber: "print"
revealjs-url: "../assets/reveal.js-6.0.2/"
link-citations: true
---

# content

- software development life cycle
- waterfal
- V model
- incremental
- agile
    - SCRUM
- kanban

# waterfall model

![](figures/waterfall.drawio.svg){width=750}

::: notes
- earliest SDLC model
- the origin of the name is that the progress flows in one direction, downwards like a waterfall
- not iterative, not flexible
- linear, sequential phases
:::

## criticism

- Clients may not know exactly what their requirements are before they see working software and so change their requirements, leading to redesign, redevelopment, and retesting, and increased costs. [@parnas1986rational]
- In most cases the people who comission the building of the a software system do not know exactly what they want and are unable to tell us all they know.

## modified waterfall model

![based on Figure 4 of [@royce1970managing]](figures/waterfall_modified.drawio.svg){width=750}

::: {.text-align-left}
why is this important?
:::


# V model [@forsberg1991relationship]

:::::::::::: {.columns}
::::::::: {.column width="50%"}
- still rigid
- each phase has output and a review process
    - errors are found at [early stage](){width=500 data-preview-image="figures/cost_of_fixing.drawio.svg" data-preview-fit="contain"}
    - decreases the risk of failure
- large to small: testing is done in a hierarchical perspective
- testing centralism

:::::::::
::::::::: {.column width="50%"}
:::::: {.r-stack}
![based on [guru99.com's image](https://www.guru99.com/images/6-2015/052715_0904_GuidetoSDLC3.png)](figures/v_model_handdrawn.drawio.svg){width=500 data-preview-image="figures/v_model.drawio.svg" data-preview-fit="contain"}
::::::
:::::::::
::::::::::::

::: {.text-smaller .mt-2}
The *unit testing* will be discussed later in the testing chapter. For now it is enough to know that it is a tool to test the lower level part of the software.
:::

# iterative model

:::::::::::: {.columns}
::::::::: {.column width="50%"}
- software is built incrementally,
    - with each iteration adding new features or refining existing ones
- possible to get feedback after each iteration
- can be rigid within an iteration

:::::::::
::::::::: {.column width="50%"}
:::::: {.r-stack}
![](figures/iterative.drawio.svg){width=500 data-preview-image="figures/iterative.drawio.svg" data-preview-fit="contain"}
::::::
:::::::::
::::::::::::


## extreme programming

- advocates frequent releases in short development cycles
- intended to improve productivity and introduce checkpoints at which new customer requirements can be adopted

:::::::::::: {.columns}
::::::::: {.column width="50%"}
- features
    - programming in pairs,
    - doing extensive code review,
    - unit testing of all code,
    - not programming features until they are actually needed,
    - flat management structure

:::::::::
::::::::: {.column width="50%"}
![[based on [@yerukala2023what]]{.text-smaller}](figures/extreme_programming.drawio.svg){width=500 data-preview-image="figures/extreme_programming_white.drawio.svg" data-preview-fit="contain"}

:::::::::
::::::::::::

:::{.text-align-left}
- considered a type of agile software development
:::

:::{.text-smaller .mt-2}
spike is a task for exploring or answering questions, not delivering a product
:::

# agile model

:::::::::::: {.columns}
::::::::: {.column width="50%" .mt-2}
- continuous collaboration and 
- fast response to change
- while the iterative model takes a more gradual approach,
    - building up the final product over multiple iterations
- SCRUM is an agile methodology

:::::::::
::::::::: {.column width="50%"}
![](figures/agile.drawio.svg){width=500}
:::::::::
::::::::::::


# the agile manifesto

> We are uncovering better ways of developing software by doing it and helping others do it. Through this work we have come to value:
>
> - **Individuals and interactions** over processes and tools
> - **Working software** over comprehensive documentation
> - **Customer collaboration** over contract negotiation
> - **Responding to change** over following a plan
>
> That is, while there is value in the items on the right, we value the items on the left more.

[agilemanifesto.org](https://agilemanifesto.org/)


[Principles behind the Agile Manifesto](https://agilemanifesto.org/principles.html)

::: notes
- The agile does not mean a specific methodology, so SCRUM is not the only agile approach (the course will cover SCRUM later), and agile is not the only approach.
<!-- - Processes and protocols are established with good reason, but they cannot be more important than people. -->
- The documentation is still important, the course will cover later what and how should be documented, but the point is no matter how much documentation you have, if the software does not work as expected.
- In the business world, contracts are important, especially contract violations and the penalty clauses, but customers should be treated as a partner, and collaborative communication should come first, before giving more jobs to the lawyers.
- Planing is import (even having a plan B is often advisable), but the world is in constant change, so flexibility is required. Compared to the waterfall, which requires you to follow the initial plan, agile allows changes during the development. Remember, programming is more like gardening.

There are also twelve principles behind the Agile Manifesto, that provides some more detailed interpretation for the values. 
:::


## Principles behind the Agile Manifesto

1. Our highest priority is to satisfy the customer through **early and continuous delivery of valuable software**.
2. Welcome changing requirements, even late in development. Agile processes harness change for the customer's competitive advantage.
    - [a feedback is something that represent value, so change requests should be welcomed]{.text-smaller}
    - [from a users' perspective: small changes are easier to adapt, than drastic restructurings]{.text-smaller}
3. **Deliver working software frequently**, from a couple of weeks to a couple of months, with a preference to the shorter timescale.
    - [significant seep-up compared to the waterfall]{.text-smaller}
4. Business people and developers must work together daily throughout the project.
5. Build projects around motivated individuals. Give them the environment and support they need, and trust them to get the job done. &larr; **scrum master**
6. The most efficient and effective method of conveying information to and within a development team is face-to-face conversation.

::: notes
> Release early. Release often. And listen to your customers.
>
> Eric S. Raymond: The Cathedral and the Bazaar (1997)

One of the main principle of agile is to collaborate with the customer, who should be involved into the development. Show them the software as soon as possible and ask for feedback.
Feedback means there will be change requests.
:::


## Principles behind the Agile Manifesto

7. **Working software is the primary measure of progress.**
8. Agile processes promote sustainable development. The sponsors, developers, and users should be able to maintain a constant pace indefinitely.
9. Continuous attention to technical excellence and good design enhances agility.
10. **Simplicity--the art of maximizing the amount of work not done--is essential.**
    - [see KISS]{.text-smaller}
11. The best architectures, requirements, and designs emerge from **self-organizing teams**.
    - [self-organizing teams are a key element of SCRUM]{.text-smaller}
12. At regular intervals, the team reflects on how to become more effective, then tunes and adjusts its behavior accordingly.
    - [retrospectives in SCRUM]{.text-smaller}

# software craftmanship

::: {.text-smaller}
As aspiring Software Craftsmen we are raising the bar of professional software development by practicing it and helping others learn the craft. Through this work we have come to value:
:::

- Not only working software, but also **well-crafted software**
- Not only responding to change, but also **steadily adding value**
- Not only individuals and interactions, but also **a community of professionals**
- Not only customer collaboration, but also **productive partnerships**

::: {.text-smaller .mt-4}
That is, in pursuit of the items on the left we have found the items on the right to be indispensable.
:::

::: {.text-size-1}
© 2009, the undersigned.
This statement may be freely copied in any form, but only in its entirety through this notice.
:::

::: notes
From [/manifesto.softwarecraftsmanship.org](https://manifesto.softwarecraftsmanship.org/).
:::

::: notes
This reads like an answer to the agile manifesto.
The working software is good, but should well-crafted, which aligns with the ninth agile principle: "Continuous attention to technical excellence and good design enhances agility."
:::

## software craftsmanship in the era of vibes

> Most people are talking about how AI can help us make software faster and help us make more software.
> As craftspeople, we should look at AI and ask, "How can this help me build better software?
>
> -- [Nathan Sobo](https://zed.dev/blog/software-craftsmanship-in-the-era-of-vibes)


<!--## subway map to agile practices

![](borrowed/subway_map_to_agile_practices.svg)-->

# agile vs. waterfall

| agile                                 | waterfall                              |
|:-------------------------------------:|:--------------------------------------:|
| incremental                           | sequential                             |
| phases repeated                       | phases completed exactly once          |
| flexible                              | rigid                                  |
| allows changes during the development | no change once the development started |

::: {.mt-3 .text-larger}
can waterfall work? 
:::

## agile vs. waterfall

Can waterfall work? Yes, it can, if the customer exactly knows what they want and can express it in technical terms.

Although usually the customer does not know what they want, so agile usually work better.

# spec-driven development (SDD)

::: {.wide-quote .text-smaller}
> Spec-Driven Development (SDD) revives the old idea of heavy documentation before coding -- an echo of the Waterfall era. While it promises structure for AI-driven programming, it risks burying agility under layers of Markdown.
>
> -- François Zaninotto [@zaninotto2025specdriven]
:::

![based on François Zaninotto' figure [@zaninotto2025specdriven]](figures/spec_driven_development.drawio.svg)


- based on a prompt, an LLM generates _product specifications_, an _implementation plan_, and a detailed _list of tasks_
- each document depends on the previous one, and users can edit the documents to refine the spec

::: {.text-smaller}
source: [Spec-Driven Development: The Waterfall Strikes Back](https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html) by François Zaninotto [@zaninotto2025specdriven]
:::

## Agile + Coding Agents

- for solving the problem of non-deterministic development, agile traded predictability for adaptability
- coding agents can build reliable software when problems are simple enough
- split complex requirements into multiple simple ones (avoid heavy design docs)
- lean startup–inspired workflow:
  1. identify the next most risky assumption
  2. design the simplest experiment to test it
  3. develop the experiment; if it fails, return to #2; if it succeeds, repeat from #1
  
::: {.text-smaller .mt-2}
source: [Spec-Driven Development: The Waterfall Strikes Back](https://marmelab.com/blog/2025/11/12/spec-driven-development-waterfall-strikes-back.html) by François Zaninotto [@zaninotto2025specdriven]
:::

# summary {data-background-iframe="mindmap/sdlc.html" data-background-interactive="true" .text-align-left}

::: {.mt-8}
:::

# references

::: {#refs}
:::
