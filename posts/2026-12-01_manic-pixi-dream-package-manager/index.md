---
title: "Manic [Pixi] Dream [Package Manager]"
description: "I exist solely to teach broodingly soulful ArcGIS users to embrace life and its infinite mysteries and adventures"
date: "2026-12-01"
image: "/img/posts/2026-10-19-clerks-monologue.png"
categories: ["ArcGIS", "Python", "Pixi"]
aliases: ["/2026/12/01/manix-pixi-dream-package-manager.html"]
---
With the same tone and nonchalance of Silent Bob's only spoken line in the 1994 indie comedy, Clerks, I wrote
the following in the GIS Discord to sum up my thoughts on the necessity of utilizing `pixi` in Esri-landia.

> I highly doubt anyone is using pixi right now for Esri stuff. Most programmers that use Esri can't even bother to use version control.

While that might be a completely fair and totally unbiased accounting of the state of programming in
Esri-landia; I think the more fun thing to do here is a walkthrough of using `pixi` for ArcGIS with
a meta-narrative on the manic pixie dream girl (MPDG) trope. And if you're thinking, wow, that sounds
great, then you're in for a treat.

:::{.callout-note}
Hopefully this is a fun narrative device we're building, that said, we're going to cover *quite a lot* of topics. 
Unfortunately, that means we'll be leaving tons of interesting ideas on the metaphorical *cutting room floor*. 
I'll do my best to Peter Jackson my way through our, now, very hyped theme.

So grab some popcorn, dim the lights, and get ready to suspend your disbelief.
:::

![Eternal Sunshine of the Spotless Mind (2004)](/img/posts/2026-10-19-eternal-sunshine.jpg){fig-alt="An image of the male protagonist from Eternal Sunshine of the Spotless Mind (2004)"}

## on the origins of the Manic Pixie Dream Girl [MPDG]

This little gem lives in a special time-period on the internet; recent enough to be linked on a variety of 
blogs and sites, and old enough to have been scrubbed from its original location. Lucky for us, and possibly 
in its own time-limited way, [we have the waybackmachine](https://web.archive.org/web/20140221041236/http://www.avclub.com/article/the-bataan-death-march-of-whimsy-case-file-1-emeli-15577):

I read the article and yikes. That is not kind. And funnily enough, a decade on, the author also regrets 
what he's unleashed upon the world, which I really respect. Personal growth and some healthy self-loathing 
is great. We'll do our best to operate on the subject matter in a sterile kind of way and avoid gender tropes.

> Dunst embodies a character type I like to call The Manic Pixie Dream Girl (see Natalie Portman in Garden State for another prime example). The Manic Pixie Dream Girl exists solely in the fevered imaginations of sensitive writer-directors to teach broodingly soulful young men to embrace life and its infinite mysteries and adventures. (Rabin)

The concept here is two-fold that writers/directors:

1. treat a human person (within the in-universe) as a plot tool/device to further the personal journey of the hero/protagonist
2. over-exaggerate personality traits/characteristics to the point of absurdity

In the time since that article, the term really embedded itself into the cultural psyche. Not that the trope 
didn't exist before then, but now it had a catchy term. And instead of trying to write more  effective,
believable characters, we kind of go hard into it. Which, I guess, is why tropes are tropes. The more 
problematic portion of the term's proliferation is the utilization of it as a pejorative, to be casually
hurled at any female character to the point of dismissiveness for any trait/action with which the reviewer
might take offence.

![Garden State (2004)](/img/posts/2026-10-19-garden-state.jpg){fig-alt="An image of the male protagonist from Garden State (2004)"}

## on the origins of the Manic Pixi Dream Package Manager [MPDPM]

If you've never used Python outside of the distribution that ships with ArcGIS Pro (or ArcMap before that), you 
may not fully appreciate how the Python ecosystem interconnects. Sure, you've tip-toed into dataframes, called 
libraries like:\

```python
import pandas as pd # or something like that
from arcgis import gis,
```

and maybe even checked the version of the library you were using, using a dunder method `__version__` or
a more modern implementation like `importlib.version("requests")`; and through the tireless work of the
developer-elves in Esri-landia, you don't need to understand [Python package management]. [it. just. works.]{.smallcaps}

But. Python. Is not monolith. It is legion.

![](/img/posts/2026-10-19-python-is-a-mess.gif){fig-alt="Bubba's shrimp monologue from Forrest Gump, shrimp references are replaced with Python references and quoted immediately below."}

> Anyway, like I was sayin', Python is a mess. There's the Python language, the Python interpreter, Python modules, Python packages, Python libraries. There's uh, zero-dependency libraries, pure Python libraries, non-pure Python libraries. C/C++ extensions, Cython modules, Rust extensions. There's highly coupled ecosystems, transitive dependency-heavy libaries, monolothic packages, wrapper libraries, required dependencies, feature dependencies, development dependencies, source distributions, universal wheels, platform-specific binary wheels. That—that's about it.

The concept here is two-fold that in Python:

1. package management is messy
2. package managers are a mess

One might ask, what is package management?\
And that's a great question.

![Elizabethtown (2005)](/img/posts/2026-10-19-elizabethtown.jpg){fig-alt="An image of the male protagonist from Elizabethtown (2005)"}

### package management is messy

In the Python ecosystem, depending on how a module, package, or library (for succinctness, we'll just refer to 
all of these collectively as ***packages*** moving forward) is structured, it will have certain dependencies. For 
items that are "zero-dependency" and "pure Python", that dependency will be tied to a specific minimum version 
of Python the language (the latest is currently `3.15.x`). "Pure Python" packages will have both a minimum language 
version and then will also depend on a minimum version of some other package(s), which themselves could depend 
on other package(s) with yet even more requirements. As you install more packages into your environment; these 
dependencies grow. Soon, you run into issues.

the latest version of the package you want to install is incompatible with:

- some other package (installed at its current version) in your environment
- your current version of Python the language in your environment

then choices start being made:

- do we run the latest version of `package x`?
- even if it means running an older version of `package y`?
- if so, do we lose any features that we were relying on in `package y`?
- what's the highest version of `package x` that's compatible with the deployed features in `package y`?
- can we use `package z` instead of `package y` so that we can run the latest in `package x`?

If all of that sounds like the absolutely worst and most boring question-set that you need to answer instead
of actually programming, well, you'd be right. And that's just pure-Python things. We enter into a parallel
world for Python packages that depend on packages written in other languages. Meaning, we have to install
that other language's package(s), often as a binary file(s), and ensure that ***it*** doesn't conflict with
other packages.

Dependency, upon dependency, ad nauseum.

This state of affairs is generally package management.\
Figuring out what you actually need to run the package that you're interested in;\
making sure that it plays nice with existing packages in your environment.

:::{.callout-note}
[**Types of packages**]{.smallcaps}

- [**zero-dependency**]{.smallcaps} - does not require any dependencies beyond the Python language and its standard library
- [**pure Python**]{.smallcaps} - written in only Python; however, it may have dependencies on other packages that are also written in only Python
- [**non-pure Python**]{.smallcaps} - contains code that is not Python; in one or more locations, or its dependencies rely on code not written in Python
:::

Having just learned about package management, one might then ask,\
what are package managers?

![Stranger than Fiction (2006)](/img/posts/2026-10-19-stranger-than-fiction.jpg){fig-alt="An image of the male protagonist from Stranger than Fiction (2006)"}

### package managers are a mess

Or rather, what does a package manager *really do*?\
And that answer is both simple and complicated.

**Simply**, it *manages* the *packages*; doing its best to ensure that all of the packages in your environment play 
nicely together.\
**Complicatedly**, package managers perform complex algorithmic work, a process called *solving*, that discovers which 
set of package versions are able to work together without breaking your environment.

And when I say breaking your environment, I quite literally mean, broken; if the solve is not performed correctly, 
certain packages may refuse to load (read: not being able to `import xyz`), or certain features/functions within a 
package might break (read: insert some scary Python error that looks totally hideous and when you put it in your 
search engine, it brings up a variety of GitHub discussions where people, much smarter than me, discuss things far 
and beyond the scope of this article) or might not work as expected (read: some kind of bug behavior). 

And what do I mean, package managers are a mess?

Well, there are quite a few package managers that exist, they all do things differently from each other (the
Python maintainers elected not to enforce a set of standards in order to encourage the proliferation of different
approaches to the package management problem), some only handle pure Python packages, others excel in the
non-Python language dependent packages, and they generally don't place nice together.

We'll just have a ~~quick~~ flash-back montage of package management in Python:

- **1991** Python (`0.9.0`) publicly released 
    - `.py` files individually (mailing lists, websites, or FTP servers)
- **1998** `distutils` released
    - packaging modules & versioning
    - installing & amending packages
    - compiling packages with C-extensions
    - added into the standard library (2000)
    - introduced `setup.py` file
- **2000** Python (`2.0.0`)
- **2002**
    - [PEP 301](https://peps.python.org/pep-0301/)
        - centralized package index proposed
- **2003**
    - [PEP 314](https://peps.python.org/pep-0314/)
        - the concept of requirements is created to track dependencies
    - Python Package Index [PyPI](https://pypi.org/) (we'll use `pypi` moving forward) is live
- **2004** `setuptools` released
    - an extension of the `disutils` package
    - the `.egg` file is introduced
    - dependencies now able to be handled via `install_requires`
- **2006** `numpy` version `1.0.0` released
    - requires a C compiler 
- **2007** `virtualenv` released
    - virtual isolation for managing multiple Python environments
    - added into the standard library (2012) as `venv`
- **2008** Python (`3.0.0`)
    - `pip` released; a recursive acronym for "Pip Installs Packages"
        - packages can now be easily uninstalled
        - `requirements.txt` standard introduced for versioning and dependencies
        - bundled with Python `2.7`/`3.4` (2014)
    - the `pip` and `virtualenv` combo becomes a clearn, reproducible, method for building isolated project directories
- **2010** `matplotlib` `1.0.0` released
    - requires a C/C++ compiler
- **2011** Python Packaging Authority (PyPA) created
    - takes over maintenance of `pip` and `virtualenv`
- **2012**
    - [PEP 427](https://peps.python.org/pep-0427/)
        - the wheel format is proposed `.whl` file
    - the `anaconda` Python distribution is released
        - curated to handle package dependency hell
        - open-sourced `conda`, a tool written in Python for updating `anaconda` packages
    - `pyenv` is released
        - solves the problem of multiple Python installations on the same machine
- **2013**
    - Python 3 support for `conda` (`1.8`)
    - `miniconda` is released, a lightweight alternative to the full-blown `anaconda`
- **2016**
    - [PEP 518](https://peps.python.org/pep-0518/)
        - build dependency file standard
        - uses `pyproject.toml` file (Tom's Obvious, Minimal Language)
        - throws some hot shade on all the lesser formats `.ini`, `.cfg`, `.yaml`, `.json`
        - some great backstory on `disutils` and `setuptools` a flashback within a flashback if you will
    - ArcGIS Pro 1.3 is released
        - utilizes `miniconda` to manage its Python  distribution
    - `conda-forge` becomes the open-source platform for publishing `conda` packages
- **2017**
    - ArcGIS Pro 1.4 is released
        - exposes `miniconda` within the GUI allowing for user management
    - `pipenv` is released
        - attempts to unify `pip` and `virtualenv`
        - introduces the `pipfile.lock` file
        - locking times are horrendously slow
- **2018**
    - `poetry` is released
        - introduces the `poetry.lock` file
        - recorded all transitive dependencies
        - consolidated both developer `requirements-dev.txt` and     production requirements `requirements.txt` into the `pyproject.toml` 
        - `poetry build` cleanly packaged packages into the modern `.whl` standard
        - `poetry publish` easily packages packages to `pypi`, removing the need for `setup.py`
        - automatic creation of virtual environments
    - `pipx` is released
        - installs Python CLIs into isolated environments
- **2019**
    - `mamba` alpha released
        - as the amount of packages available via `conda` increased, the Boolean satisfiability problem (SAT) solver became notoriously slow, `mamba` solves that with a fast, C++ reimplementation of the SAT solver powering the `conda` package manager
    - open-source `miniforge` installer introduced to provide suppoer to Linux architectures
- **2020**
    - [PEP 621](https://peps.python.org/pep-0621/)
        - metadata standard introduced 
    - `pdm` is released
        - aimed to resolve some of `poetry`'s biggest short-comings
        - fully PEP 621 compliant, standardized `pyproject.toml`
        - plug-and-play backend with other systems 
        - cross-platform `pdm.lock`
    - anaconda and miniconda become subject to commercial licensing terms
- **2022** `hatch` is released
    - fully PEP 621 compliant, standardized `pyproject.toml`
    - plug-and-play backend with other systems 
    - automatic Python version management `hatch python install`
    - governed by PyPA
- **2023**
    - `mamba` becomes the default solver in `conda` (`23.10`)
        - implemented in `anaconda`, `miniconda`, `miniforge`
    - `rye` is released
        - an all-in-one wrapper experience that bundled a variety of tooling: (downloading Python, linting/formatting, virtualenv, building wheels, publishing, locking/dependencies)
    - `pixie` is released
- **2024**
    - `uv` is released
        - dependency resolver built in Rust (10x-100x faster than previous Python implementations like `pip`, `pipenv`, `poetry`)
        - fully PEP 621 compliant, standardized `pyproject.toml`
        - replaces/handles installation and environment creation (`pip`, `pip-tools`, `virtualenv`)
        - replaces/handles Python version management (`pyenv`, `hatch`)
        - replaces/handles project creation (`poetry`, `pdm`)
        - replaces/handles CLI installations (`pipx`)
        

And that brings us to now. In the year of our Lord and Savior Saint Jack, 2025.

ArcGIS Pro utilizes `miniconda` as its `conda` package manager. `conda` still suffers from problems being solved by
pure-Python package managers, like, transitive dependencies and becomes even more fragile when those dependencies
aren't pinned. So, things are *relatively* easy when your environment has just a few packages; however, when you
step into the Esri-landia cinematic universe you're dealing with approximately 350 packages, each with their own
story-arcs, prequels, and tie-in events.

![(500) Days of Summer (2009)](/img/posts/2026-10-19-500-days.jpg){fig-alt="An image of the male protagonist from (500) Days of Summer (2009)"}

## precisely describing the MPDG

In the [[*International Journal of Young Adult Literature, Vol. 2, No.1*]{.underline}](https://doi.org/10.24877/ijyal.49)
Dr. Jennifer Gouck presents a framework in five stages that defines the narrative arc of the typical MPDG fiction.
Similar to the Hero's Journey, Gouck's model outlines the key themes shared amongst any protagonist during their
Pixie encounter.

This reduction serves to accurately identify and articulate both the objectification and erasure of the Pixie as
an independent character. When described in this way, the mythical aspect of the Pixie is center-stage-- --an
other-wordly force, that may visit but never inhabit the human realm. 

The model is presented as such:

>1. Beginnings
>    - The reader is introduced to a sad, White, heterosexual, cisgender, male, middle-class protagonist, typically living in American suburbia.
>
>2. Setting Up the Mystique
>    - The MPDG character comes into the protagonist’s life, seemingly appearing from nowhere. She is both intriguing and beautiful, marked by the protagonist as ‘not like other girls’. This intrigue is reinforced by a secret she keeps from both the protagonist and the rest of her peers.
>
>3. Becoming Friends, Adventuring Together
>    - The MPDG and the protagonist become friends and spend lots of time together, often resulting in spontaneous adventure. At this point, the ‘Manic’ in MPDG can, but does not always, become apparent.
>
>4. A Bump in the Road
>    - The MPDG and the protagonist have a heated argument, during or shortly after which her secret is revealed. In some novels, it is the protagonist’s discovery of the secret behind the Pixie’s back that begins the argument. If the Pixie is to be given a tragic backstory, this usually happens here. The MPDG temporarily disappears from the narrative.
>
>5. Reunions, Goodbyes, and The Final Monologue
>    - The Pixie and the protagonist are reunited and there is some sort of resolution between them, usually under melodramatic circumstances. The MPDG then disappears from the narrative for a second and final time. The novel ends shortly after, its closing pages dedicated to a philosophical and/or reflective monologue from the male protagonist.

While I feel there's little that I can provide in the way of analysis or insight into the Gouck Model, it does prompt
me to consider the formula that might exist to explain our own relationship and work within the geospatial industry.
For individuals who interact solely with Esri products, is that existence somewhat Pixie-like? When our entire
experience is tied to Esri as protagonist, in what ways do we exercise any meaningful agency? Or rather, do we possess
power and depth outside of the application of their software? Are we dreamer or dream?

In a formulaic twist that should surprise no one at this point, much like the Pixie existing for the sake of the
personal growth of the protagonist, enumerating the MPDG narrative framework exists in this article only to provide
thematic structure to the `pixi` technical discourse. 

> In other words, the protagonist is entirely unremarkable – almost painfully average. (Gouck)

![Ruby Sparks (2010)](/img/posts/2026-10-19-ruby-sparks.jpg){fig-alt="An image of the male protagonist from Ruby Sparks (2010)"}

## precisely describing the MPDPM

Developed by the creator of `mamba` and his company `prefix.dev`, they follow the model of building open source software
and then selling enterprise support, hosting, and security; `pixi` is a portion of their open source portfolio that
includes `parselmouth`, `rattler`, `rattler-build`, `resolvo`, and `rip`. In their own words:

> We wanted to make it easier to work on cool stuff vs. the annoying but necessary things that go into setting up and
> deploying environments: managing packages, dependencies, libraries, and way too many repetitive tasks. It's why we've
> chosen to focus on innovating in package management for Python, Rust, and C++. We want to make developers more productive. (prefix.dev)

Slipping back into our own cinematic realm, the `pixi` package manager aims to solve the recurring problems that previous
package managers have attempted to tackle in various forms. Certainly less thought-out than a narrative framework, this
subset follows what are, hopefully, apparent improvements to a variety of drawbacks outlined in the sections above.

1. melding `conda` and `pypi`
2. ~~`conda`~~ `mamba`, but ~~fast~~ fast-er
3. wrangling reproducibility
4. an island unto oneself
5. lightening the load with disk efficiency

And true to theme, we'll just avoid a top-line description of the `pixi` altogether, so that we can lean into that
mystique of, *[it's] not like other [package managers]*.

### melding `conda` and `pypi`

For more than a decade now, package management has been developing in parallel approaches to the problems of pure Python
and compiled libraries. And each of these approaches has successfully tackled problems that prompted their genesis; to
what extent is subjective. And each iteration has exposed yet more issues; or rather, exposed both bottlenecks and nuance.
The development of these package managers has been performed in waves, with more or less traction and longevity, depending
on a variety of factors.

> *"...every unhappy [package manager] is unhappy in its own way"*\
> &emsp;&emsp;&emsp;\- Leo Tolstoy

Eschewing an either-or approach, `pixi` builds on top of solutions that already work and then weaves them together into a single experience. In what might seem like a break with the status quo: the uniformity of the separation of these package management systems.

The creators began from the conceptual baseline:

> *dependency management should feel magical* (prefix.dev)

The `pixi` takes a `conda`-first approach:

> 1. resolve the `conda` dependencies
> 2. map the `conda` packages to `pypi` packages
> 3. resolve the remaining `pypi` dependencies

`conda` dependencies are *resolved* through the aptly named `resolvo` library (SAT solver), written in Rust and implemented
via `rattler`, a Rust crates approach for handling `conda` packages. These are then mapped to their `pypi` counterparts
using the `parselmouth` library. `pypi` dependencies are then resolved using the open-source `pubgrub` library
(SAT solver), written in Rust and implemented via the `uv` library (maintained by Astral, acquired by OpenAI's Codex
group), also written in Rust. These are then written to the `pixi.lock` file (more on that later).

And really, when we write it out like that, it seems fairly straightforward. All the *manic* magic is happening in the
backend where a lot of thoughtful programming goes into making it "just work" and providing a smooth developer experience.
All of this working with existing methodologies and bringing them out to their logical end-state.

> In this way, although she is hailed as being ‘quirky’ and ‘not like other girls’, the MPDG is in fact a cultural steam valve, masquerading as difference while reinforcing the norm. (Gouck)

### ~~`conda`~~ `mamba`, but ~~fast~~ fast-er

Maybe some of the first questions a reader may have are,

"but how fast?" and\
"but why fast?";\

these are excellent divingoff points.

#### but how fast

I think here I waffled between why this section is so brief vs. running the benchmarks myself.

- anecdotally a user suggests a 3-5x increase
- a posted benchmark shows installation time
    - 7.5x faster than `conda` 
    - 4.8x faster than `mamba`

I chose brevity.

#### but why fast

As detailed above, there isn't a single step to the process of creating an environment. Each step of the process has
to be considered in series, we'll move through the portions that deal solely with `conda` here:

If we remember from our timeline above, the SAT solver that powers `conda` is `libsolv`, written in C++; the solver
at the heart of `mamba`. The SAT solver that powers `pixi` is `resolvo`, it is more or less a port of the `libsolv` into
Rust; however, the architecture diverged in a few significant ways. This set is detailed by one of the creators in an
issue regarding the subject in the `mamba` github repo.

> ...I dont think the fact that our tools are written in Rust offer anything that is fundamentally faster than C++. But there are a few things that we do that help speed things up:
> 
> - We link files in parallel and can in some cases link entire directories with a single syscall.
> - We intelligently read/parse only the parts of the repodata that are needed for solving. We also implemented sharded repodata which makes this even faster (its not even used in the benchmark yet).
> - We reimplemented the solver from scratch which outperforms libsolv. We also made significant improvements to it since that blog was written. (There is a proposal to use the same solver in mamba)...
> [github.com/mamba-org/mamba/issues/3728](github.com/mamba-org/mamba/issues/3728)

And maybe I've been a bit too general in throwing around the word `conda`. `conda` is technically the entire ecosystem
in which compiled libraries are handled. As noted in the timeline, the process by which `conda` (here let's think
`anaconda`, `miniconda`, and `miniforge`) performs package management, is written in Python. `mamba` (and `micromamba`)
are written in C++. The difference then for `pixi` is that its package management library `rattler`, written in Rust;
handles the same tasks of package management within the `conda` ecosystem but utilizing a Rust crates methodology.   

Bringing it back to Esri-landia, from the timeline, we know that ArcGIS Pro uses `miniconda` to distribute its Python
environment and the package management is done via `conda`. Up to version 3.2, ArcGIS Pro's distribution used `conda`'s
Python-based SAT solver. At version 3.3, the distribution ships with `mamba`'s C++ SAT solver.

In the current short-term supported version, ArcGIS Pro 3.8, and the long-term support version, ArcGIS Pro 3.7 each utilizes
the `mamba` SAT solver and the `conda` package management. Even so. Still excruciatingly slow to handle the builds requiring `arcpy`.

### wrangling reproducibility

This is accomplished through the magic of metadata. Or rather, ensuring that every package is tracked and enforced through
the utilization of the `pixi.lock` file; and that a workspace's (`pixi`'s terminology for a project directory) dependencies
are enumerated in the `pixi.toml` file (in Python the PEP standard is a `pyproject.toml` so that can also be used in your
Python workspaces to support collaboration with the non-`pixi`-seeaking protagonists). Starting with the `pixi.toml`,
this is the manifest of the entire workspace. And it's doing a lot:

- tracking supported platforms (think: linux, mac, windows)
- tracking variants (think: deployment tiers development / production and versions of Python / R / Rust / etc)
- tracking dependencies (think: channels / packages across `conda` and packages in `pypi`)
- tasks (automations) (think: CI/CD pipelines and bash scripting)

Once an accurate manifest has been resolved for the dependencies specified within the `pixi.toml`, those packages are
then written into a human-readable lock file `pixi.lock`. With this information, `pixi` can faithfully re-create a given
environment; an issue that ArcGIS Pro has consistently struggled with throughout the 3.x major release. 

### an island unto oneself

One of the best aspects, especially from working almost exclusively in `conda`, is that `pixi` creates truly isolated
environments. A shared experience, for possibly all users that have dabbled in `conda` outside of the ArcGIS Pro GUI, is
accidentally polluting the `base` environment, learning about the `revision` feature, and likely ending with tears and a
clean re-install.

`pixi` doesn't do that. It doesn't have a `base` environment. Every workspace is encapsulated within the `pixi.toml`.
Installations within one workspace will not affect other workspaces by design, conceptually, workspaces function similarly
to the environment model used in `conda`. In this way you can continue to separate various environments that may be bespoke
to a given workflow. Which is actually a great segue to our next section.

### lightening the load with disk efficiency

Perhaps your shop isn't resource constrained.\
Perhaps you've got a TB+ of storage just chilling on your workstation.\
Perhaps, you may be intimately familiar with the pain of constantly having to jettison `conda` environments to make room
on your hard drive.

For those in the know, an `arcgispro-py3` environment is somewhere between 3-5GB. Depending on how
many non-stock workflows you have, and how nicely they play with each other, you can be spawning dozens of GBs worth of
environments.

By default, `pixi` references existing packages. Which makes sense. Why should we carry the entire load of ArcGIS Pro's
Python distribution when we're adding / changing a handful of libraries. For an optimized case, i.e. a set of workspaces
that are built around a single minor version of ArcGIS Pro, the storage cost of additional clones would be miniscule. For
me, working in a relatively resource-constrained shop, this feature is almost life-changing.

And now that we've, in a fairly limited way, precisely described the MPDPM. We're ready for our melodramatic finish. A
very minimal technical demo.

![Scott Pilgrim vs. the World (2012)](/img/posts/2026-10-19-scott-pilgrim.jpg){fig-alt="An image of the male protagonist from Scott Pilgrim vs. the World (2012)"}

## soulful ArcGIS users need to embrace life and its infinite mysteries and adventures

> In each of her manifestations, the Pixie exists solely to enrich the life of the White cisgender, heterosexual, middle-class male protagonist, who is often in a state of ennui before the MPDG’s arrival or, at the very least, lives an almost overwhelmingly unremarkable life. This enrichment usually comes in the form of interactions filled with whimsy and adventure, leading to a gradual opening of the protagonist’s eyes so he can see the extraordinary in the ordinary and undergo personal growth. (Gouck)

### beginnings

*Your unremarkable life continues another painstakingly average day; you are an Esri user, utilize the Windows OS, have*
*ArcGIS Pro installed on your computer, configure applications in ArcGIS Online and ArcGIS Enterprise, and whilst admiring*
*the collection of buttons you've received at various past events, wonder, if you'll go to Palm Springs or San Diego this*
*year. You don't know it yet, but today, everything changes.*

***You open a terminal.***

```bash
powershell -ExecutionPolicy Bypass -c "irm -useb https://pixi.sh/install.ps1 | iex"
```

Hopefully no surprises here. We are downloading and installing `pixi` from the terminal.

:::{.callout-tip}
`pixi` doesn't require any administrative priviledges. If you're not the most comfortable with the terminal, there is a
link to a `.msi` installer available here:\
<https://pixi.prefix.dev/latest/installation/>.

The rest of the very minimal technical demo relies heavily on the terminal so... ...there's that. `pixi` does have a GUI
feature that can be activated but it doesn't ship by default; I won't be demo-ing that. More can be read here:\
<https://prefix.dev/blog/introducing-pixi-gui>
:::

### setting up the mystique of the `pixi`

*You are navigating to a suitable directory to work through a very minimal example demo, from seemingly nowhere, you*
*notice the `pixi` available on your terminal.*

```bash
cd "some\path\on\your\plebian\windows\machine"
pixi init arc-pixi --channel esri -c conda-forge
# creates a project in the new named directory &
# sets the channels (--channel or -c) in this order: Esri, conda-forge
```

```bash
cd "arc-pixi"
pixi workspace register # this creates a link to your workspace
```

```bash
pixi config set --local run-post-link-scripts insecure ## see callout below
pixi add arcpy=3.7
pixi config set --local run-post-link-scripts false ## see callout below
```

Altogether, what we're doing here is to create a workspace in `pixi`, called `arc-pixi`, and register that workspace so it
is accessible from terminal in other locations (conceptually similar to a `conda` environment). After that, we then download
`arcpy` and all of its dependencies.

*On my entirely unremarkable workstation*, this build process took 5 minutes and 2 seconds.

:::{.callout-caution}
Running the above without the `config set` lines will get you this scary little gem:

```txt
WARN Skipped running the post-link scripts because `run-post-link-scripts` = `false`
        - Scripts/.arcpy-base-post-link.bat

To enable them, run:
        pixi config set --local run-post-link-scripts insecure

More info:
        https://pixi.sh/latest/reference/pixi_configuration/#run-post-link-scripts
```

If you're wondering what is the script that was attemping to run, it was the thing to check the ArcGIS Pro DLLs
and alert you if it didn't work:

```bat
"%prefix%\python.exe" -c "import arcpy_init; arcpy_init.install()" >> "%prefix%\.messages.txt" 2>&1

if %errorlevel% neq 0 (
    echo Unable to link ArcPy DLLs to environment.
)
```

So, all in all, maybe turn on `run-post-link-scripts` just for the Esri-landia installs. Then turn it off again.
:::

As always, let's run a quick little test to make sure that we, uh, *akshually* got `arcpy` working.

```bash
pixi run python
```

```python
import sys
print(sys.executable) #this outputs the path of the python.exe within the pixi workspace
import arcpy
sr = arcpy.SpatialReference(4326)
pt = arcpy.Point(0,0,0,0)
print(f"Hello [Null Island]! {arcpy.PointGeometry(pt,sr).WKT}") # Hello [Null Island]! POINT (0 0)
```

Neat. Now let's see it be... ...*not like other package managers*.

```bash
cd ..
pixi init arc-pixi-mpdpm -c esri -c conda-forge
cd arc-pixi-mpdpm
pixi add arcpy=3.7
```

22 seconds.

As we talked about above, this is fast because we're referencing a lot of data that already exists in the cache. The
workspace itself takes up about about 1.5GB, with the global cache absorbing an additional 1.7GB of that storage for all
other workspaces that share the same packages/versions as our current copy of `arcpy` and all of its dependencies. I'm sure
there's a clever analogy in here to encapsulate the idea that the caching of existing packages is similar to the pixie's
"masquerade" of difference while simultaneously reinforcing the societal norms.

### becoming friends, adventuring together

*The `pixi` innately understands that the listlessness and ennui derived from living wholly within the confines of the*
*vendor-curated sandbox can only be dispelled through the exploration of the infinite joy of open source.*

***Your friendship begins with a scavenger hunt for all of our favorite hard-to-build environments.***

```bash
pixi init arc-geopandas -c esri -c conda-forge
pixi workspace register --manifest-path arc-geopandas
pixi add -m arc-geopandas arcpy=3.7 geopandas fiona
```

Assuming we're in the home directory from the beginning, we create a new workspace called `arc-geopandas`, we can then
register that workspace (without having to change directories) using the manifest long form (i.e. the `pixi.toml` or the
`pyproject.toml`) `--manifest-path`, and finally, using the manifest short form `-m` we add in `arcpy` and `geopandas`.

We can quickly test it:

```bash
pixi run --workspace arc-geopandas python
```

```python
import arcpy # yay no errors
import geopandas
```

:::{.callout-tip}
These `pixi` workspaces can also be added as environments within the ArcGIS Pro GUI.\
Navigate to:

- click on `Project` on the main ribbon
- then click `Package Manager` on the side menu
    - you'll need to wait a truly obnoxious amount of time while ArcGIS Pro's `miniconda` loads all the package metadata
    - this is the part of story that would be tastefully skipped over with a narrative sentence or two and the film version with a quick montage
- the gear icon to the right of the `Active Environment` drop-down menu at the top-right is called the `Environment Manager`, we'll click it
- in the new pop-up window, the directory/folder icon at the top right is called `Add existing environment`, we'll click it
- in the `Browse Environments` pop-up window, navigate to your `pixi` workspace/directory:
    - navigate through the `.pixi` directory
    - navigate through the `envs` directory
    - click on the `default` directory
    - then click `OK`

Your `pixi` environment will now be available to be used within the ArcGIS Pro GUI. You'll need to restart the program for
this change to take effect.

In `pixi`, by default, the *default* `conda` environment name is, uh, ***default***. ArcGIS Pro won't complain about this,
but you will have to rely on that italicised file path to know which workspace is which. You can create other named `conda`
environments, these are called a `feature` in `pixi`; they're intended to be used as different tiered environments, but if
having every `conda` environment named default bothers you, you're certainly able to change it.
:::

It is probably worth it to mention that the `pixi` SAT solver `resolvo` is written to maximize the version numbers of the
given packages. So above, our constraint is that `arcpy` should be at version 3.7, but `geopandas` will be at the highest
version that is still compatible with our given constraint. The default solve for our channel priority is `strict`. This
means that if a package cannot be installed from the first channel in the `channels` list, `pixi` will return an error like
this: 

```txt
Error:   × failed to solve requirements of environment 'default' for platform 'win-64'
  ├─▶   × failed to solve the environment
  │
  ╰─▶ Cannot solve the request because of: The following packages are incompatible
      └─ arcpy 3.2.* cannot be installed because there are no viable options:
         └─ arcpy 3.2 would require
            └─ sqlalchemy 1.4.*, which cannot be installed because there are no viable options:
               └─ sqlalchemy 1.4.0 | 1.4.1 | ... | 1.4.54 is excluded because due to strict
      channel priority not using this option from: 'https://conda.anaconda.org/conda-forge/'
```

Fortunately, this is fairly easy to fix, we'll pop open our manifest file (`pixi.toml` or `pyproject.toml`) and add in the
following line immediately after `channels`:

```yaml
channel-priority = "flexible" # just assume you'll always need to add this
```

The manifest file by default does not have an entry for `channel-priority` which is why we have to add it manually. This
allows the secondary / subordinate channels to fill in the gaps that the primary channel itself could not resolve. The other
option is `disabled` which will ignore channel order and instead prioritize the highest version that it can find from any
channel in the `channels` list.

With this in mind, could we pursue something a little more, adventurous? Mayhaps, `rpy2`?, so we can use some R inside of
an ArcGIS Notebook? If this sounds familiar, it certainly is. Or rather,
[some readers may be duly familiar with the obnoxious struggles we have endured thus far to get R working within ArcGIS Pro](/2026-10-07_r-you-ready-kids).
Can the `pixi` show us how effortless this can be?

A question I had when writing the previous article was, [wellllll]{.smallcaps}, how would I do this for. every. single.
version. of ArcGIS Pro? I'm constantly surprised in the GIS Discord about which versions different shops are running; due to
a variety of reasons such as dependent software, aversion to change management, lack of technical expertise (generally
because there's an ArcGIS Enterprise to be reckoned with), or for more political considerations. And at my day job I end up\
jumping between versions for testing features and defects-- --there's some long-term foreshadowing for another article here.

Back to our adventuring, an option we can utilize is `--no-install`, this allows us to check just the solve. When used this
way, we can figure out which versions of ArcGIS Pro could be used for a given kind of package. So we can quickly spam
through terminal commands to get a full listing of where it would work and where it wouldn't.

```bash
pixi init arc-rpy2-3x -c esri -c conda-forge
pixi workspace register -m arc-rpy2-3x
pixi add -m arc-rpy2-3x --no-install  arcpy=2.9 r-base rpy2
```

These solves take about 5-7 seconds each, after the solve, you can copy the `pixi.lock`, rename it to identify the target
version, and then move on to the next one. Taking an iterative approach to above, we can get information on which of our
favorite libraries are compatible with a range of ArcGIS Pro releases.

| ArcGIS Pro Version | arcpy geopandas fiona | arcpy r-base rpy-2 | arcpy geoparquet-io duckdb lonboard | arcpy deep-learning-essentials |
|:-----:|:-----:|:-----:|:-----:|:-----:|
| 2.9 | ✔ | ✔ | × | ✔ |
| 3.0 | × | × | × | × |
| 3.1 | ✔ | ✔ | × | × | 
| 3.2 | ✔ | ✔ | × | × |
| 3.3 | ✔ | ✔ | ✔ | ✔ |
| 3.4 | ✔ | ✔ | ✔ | ✔ |
| 3.5 | ✔ | ✔ | ✔ | ✔ |
| 3.6 | ✔ | ✔ | ✔ | × |
| 3.7 | ✔ | × | ✔ | × |
| 3.8 | ✔ | × | ✔ | × |

Maybe not exactly the mental picture that comes to mind when you think of whimsy, mine is normally anthropomorphized
woodland creatures in the Victorian era; obviously I'm a huge Beatrix Potter fan. A few terminal commands to check if a,
new-to-me, Python library will play nicely in Esri-landia is top-tier work whimsy.

:::{.callout-note}
A few notes.

1. obviously, version `3.0` was cursed by a fierce and powerful entity
2. The `esri` `deep-learning-essentials` package is, a whole, uh,... ...ball of yarn
    - maybe a minor expansino pack post to dive into that... ...yarn?
    - ^^^ this means, we're not going to talk about it, other than to leave that giant field of ×'s

:::

Anyway. The narrative framework needs to be proven true. So for that, we have to have...

### a bump in the road

*Was anything even real!?*\
*You said you enforced a lock file!*\
*You said you were language agnostic!*

While building out a few of the samples for this, *very minimal technical demo*, I ran into an issue that was both
frustrating to troubleshoot and absolutely bang-on for fitting into the Gouck narrative model. So this all revolves
around R. Looking above in our `rpy2` sample, you may notice that we used `pixi` to download R itself `r-base`. `pixi`
resolves R packages using the prefix `r-`. When setting this up through the GUI, we just download two R libraries like so:

```r
install.packages("arcgis", repos = c("https://r-arcgis.r-universe.dev", "https://cloud.r-project.org"))
install.packages("arcgisbinding", repos = "https://r.esri.com", type = "win.binary")
```

```bash
pixi init r-arcgis-bridge -c esri -c conda-forge
pixi workspace register -m r-arcgis-bridge
pixi add -m r-arcgis-bridge arcpy=3.7 r-base r-arcgisbinding r-arcgis
```

```txt
pixi add -m r-arcgis-bridge arcpy=3.7 r-base r-arcgisbinding r-arcgis
Error:   × failed to solve requirements of environment 'default' for platform 'win-64'
  ├─▶   × failed to solve the environment
  │
  ╰─▶ Cannot solve the request because of: No candidates were found for r-arcgis *.
```

The reason for this is there does not exist in our channels `esri`, `conda-forge` an R library called `r-arcgis`. Because
there isn't one. `r-arcgis` is a convenience function that wraps all of the R ArcGIS libraries into a single download.
Individually these libraries are:

```r
r_arcgis_is_7_libs_in_a_trenchcoat -> c("arcgisutils", "arcgislayers", "arcgisgeocode", "arcgisplaces", "arcgisrouting", "arcgispbf", "calcite")
```

We might then be forgiven for trying to do something like this:

```bash
pixi add -m r-arcgis-bridge arcpy=3.7 r-base r-arcgisbinding r-arcgisutils r-arcgislayers r-arcgisgeocode r-arcgisplaces r-arcgisrouting r-arcgispbf r-calcite
```

```txt
pixi add -m r-arcgis-bridge arcpy=3.7 r-base r-arcgisbinding r-arcgisutils r-arcgislayers r-arcgisgeocode r-arcgisplaces r-arcgisrouting r-arcgispbf r-calcite
Error:   × failed to solve requirements of environment 'default' for platform 'win-64'
  ├─▶   × failed to solve the environment
  │
  ╰─▶ Cannot solve the request because of: No candidates were found for r-arcgisutils *.
```

The assumption then is, any kind of R package should be able to be installed using some kind of `r-`; we point to `conda`,
we point to `pypi`, we point to `CRAN`-- --wrong. We don't point to `CRAN`.

There are lots of R packages on `conda-forge` (or other `conda` channels like `esri`, etc.) and that totally works great...
...for the R packages on `conda-forge`. It doesn't work great for all the packages *not* on `conda-forge`. And this I
discovered while trying to get the R-ArcGIS Bridge set up. Which isn't to say that we can't get R packages into our
environment, we just end up moving back into the realm of you-kind-of-have-to-be-an-amatuer-package-management-fancier
to build out your workspace.

> We'll walk through the steps but this likely isn't super easy to figure out for the standard protagonist.\
> &emsp;&emsp;&emsp;\- a much more hopeful me

The part that I got right was, *this likely isn't super easy to figure out*. The long and short of it was this:

- for R things, if it's not on `conda` or `pypi`, you'll need to build it from source
- you can do this with the the `pixi` `build-r` preview flag
- `git` cloning the R packages, into a centralized directory, we wanted from `CRAN`'s GitHub mirror
    - not Esri's GitHub mind you, a sidequest that led to the realization above
- then a directory of directories
    - one for each package we're building
- downloading all the unholy tools that Windows requires for building R packages as Rust crates from source
- a `pixi.toml` file for each of those directories
    - enumerating all the unholy tools that Windows requires for building R packages as Rust crates from source
- then compiling all of the R packages as Rust crates from source
    - a 20 minute adventure for a given compilation run, on *my entirely unremarkable workstation*, of which, there were many
- then a successful build! yay.

In the end, the main-level `pixi.toml` looked tidy:

```yaml
[workspace]
channels = ['esri', 'conda-forge']
channel-priority = "flexible"
name = "r-arcgis-bridge"
platforms = ['win-64']
preview = ["pixi-build"]
version = "0.1.0"

[tasks]

[package.build.backend]
name = "pixi-build-r"
channels = [
    "https://prefix.dev/pixi-build-backends",
    "https://prefix.dev/conda-forge",
]

[dependencies]
r-base = "4.5.*"

r-arcgisutils = { path = "recipes/r-arcgisutils" }
r-arcgisgeocode = { path = "recipes/r-arcgisgeocode" }
r-arcgisplaces = { path = "recipes/r-arcgisplaces" }
r-arcgisrouting = { path = "recipes/r-arcgisrouting" }
r-arcpbf = { path = "recipes/r-arcpbf" }
r-calcite = { path = "recipes/r-calcite" }
```

I guess even the `pixi.toml` for each recipe looks fine.

```yaml
[package]
name = "r-arcpbf"
version = "0.3.0"

[package.build.source]
git = "https://github.com/cran/arcpbf"
tag = "0.3.0"

[package.build.backend]
name = "pixi-build-r"
channels = ["https://prefix.dev/pixi-build-backends", "https://prefix.dev/conda-forge"]

# Windows: build with the MinGW toolchain conda-forge's r-base uses, plus the MSYS2 tools R's Makefiles expect (prefix-dev/pixi#7232, #7276).
[package.build.target.win-64.config]
compilers = []
# Current Rust std calls WaitOnAddress (synchronization.lib), which the package's Makevars.win does not link; R's link rule appends SHLIB_LIBADD. Crates using raw-dylib (e.g. chrono) need dlltool, which rustc looks up as plain dlltool.exe.
env = { MAKEFLAGS = "SHLIB_LIBADD=-lsynchronization", RUSTFLAGS = "-Cdlltool=x86_64-w64-mingw32-dlltool" }

[package.target.win-64.build-dependencies]
m2-make = "*"
m2-sed = "*"
m2-coreutils = "*"
gcc_win-64 = "*"
gxx_win-64 = "*"
m2w64-sysroot_win-64 = "*"

[package.host-dependencies]
r-base = "4.5.*"
r-arcgisutils = { path = "../r-arcgisutils" }

[package.run-dependencies]
r-arcgisutils = { path = "../r-arcgisutils" }
```

^^^ The comments here are from *le Claude LLM* explaining why it looks the way it does. Wait a minute!? *¿Le Claude? Oui, le même*.

I find it nearly impossible to walk away from something without a solution, and even less tolerable to just say, something doesn't
work. Getting through it with the help of a *magical* ***other*** makes a good bookend to the whole framework. We'll talk about it
for a bit in the next section. 

### reunions, goodbyes, and the final monologue 

But before that though, this is the bump in the road.\
The disappearance of the `pixi` from our story.\
Kind of.\
Not really.

If we wanted an easy way of adding the R packages into our workspace, we'd just `install-packages` in R like we do. But that breaks
the whole lockfile thing that we're so excited about. Does that mean a lockfile is impossible with R? No, it's just ~~a tad~~ &emsp;
~~a bit~~ &emsp; ~~very much so~~ &emsp; I continued to racahet up descriptors until I arrived at the, potentially understated-- --tedious.

#### reunions

*Sitting there, I began to consider, why was I, or any of us, really scared of the unknown?*\
*It would come to us all the same.*\
*At that moment, I chose to run towards it.*

Rounding out this, *very minimal technical demo*, we'll get to talk about another feature of the `pixi` called `tasks`.
`tasks` can be used in a variety of ways, but in broad terms, it is an automation space. [In their blog](https://prefix.dev/blog/pixi_jupyter_notebooks),
they show a sample for a `pixi.toml` where the workspace resolves the packages necessary, opens `jupyter lab`, runs a
data fetching `.py` script, and then an indexing `.py` script that depends on the completion of the data fetching script.

Using the same feature, we can grab our R packages that aren't on `conda` in a more standardized process.

```bash
pixi init r-tasks -c esri -c conda-forge
pixi workspace register -m r-tasks
pixi add -m r-tasks arcpy=3.7 r-base=4.5.* r-renv
```

^^^ this breaks, we'll ignore it for the sake of the, *very minimal technical demo*.

Inside of our `pixi.toml`, our automated process looks like this:

```yaml
[tasks]
renv-init = "Rscript -e \"renv::init(bare = TRUE)\""
renv-install-arcgis = "Rscript -e \"renv::install(c('arcgis'), repos = c('https://r-arcgis.r-universe.dev', 'https://cloud.r-project.org'))\"" # escape characters are for the birds
renv-install-arcgisbinding = """Rscript -e "install.packages('arcgisbinding', repos = c(esri = 'https://r.esri.com', CRAN = 'https://cloud.r-project.org'), type = 'win.binary'); renv::snapshot()" """ # give it up for the """ gang
renv-snapshot = "Rscript -e \"renv::snapshot()\""

setup = { cmd = "Rscript -e \"renv::restore(prompt = FALSE)\"", inputs = ["renv.lock"], outputs = ["renv/library/**"] }
```

And in that way, we'd build a secondary mechanism, based on `renv`, that will accurately track R packages through the
`renv.lock` file. `renv`, of course, being a fairly standard package and workflow for the developers that are inclined to
version control, collaborate, and otherwise follow some software development best practices; [more can be read here](https://rstudio.github.io/renv/articles/renv.html).

```bash
pixi run -w r-tasks renv-init
pixi run -w r-tasks renv-install-arcgis
pixi run -w r-tasks renv-install-arcgisbinding
```

Using that methodology, you're now juggling two lock files, but your environment would continue to be totally reproducible.
Someone who receives your `pixi` workspace would then just run `pixi run -w r-tasks setup` to get the R packages tracked by
the `renv.lock`.

And the advice here would be to front-load the heaviest R dependencies within the `pixi.toml` itself so that:

1. your workspace builds faster
2. more items are tracked through the `pixi.toml`

:::{.callout-caution}
Due to the corporate network that I'm on, I had to do a little bit more to even get this set up working. So, you may also
need to add the following into your `pixi.toml`:

```yaml
[activation.env]
CURL_HOME = "."
CURL_SSL_BACKEND = "openssl"
[dependencies]
ca-certificates = "*"
curl = "*"
```

and then create this file in your workspace:

```bash 
echo "ssl-no-revoke" > ~/.curlrc
```

This allowed me to avoid a certificate error and get the packages downloaded via `renv`. Obviously, use caution and check
with your organization for security best practices.
:::

\
> ^^^ this breaks, we'll ignore it for the sake of the *very minimal technical demo*.
> &emsp;&emsp;&emsp;\- a much more frustrated me

Now we can talk about limits and constraints.

#### goodbyes

*I sat there staring at the `pixi.lock`[et], knowing that, if I ever wanted to return to that magical moment in time, I could.*

What I thought would be a few lines of code ended up dragging me across an educational and hellish package management
scavenger hunt. Following along in the [`pixi` documentation](https://pixi.prefix.dev/latest), I'd run a few items into a
search engine here and there, trying to get further along into building R packages from source. Eventually, it became so
fruststrating, that I shoved it into *le Claude* and burned about 500k tokens to paint the following picture:

- Esri-landia is on Windows
- source compilation for R on Windows is the worst

In an article that tries to tell the very elaborate story of:

- package managers are really doing a lot AND
- this is something that should be abstracted away

I spent a large amount of time discovering that, yes, **package managers are really doing a lot** and manually managing
dependencies is super not fun, and package management, while interesting, is not something that the common user should
have to worry themselves about and instead, **this is something that should be abstracted away**.

That said, the `pixi` is great.

In most cases it made environment handling a magical experience. Super fast. Super easy. And in the difficult cases, it
even provided methods for solving those environments that just aren't available in any other package manager.

I don't need an excuse to ditch vanilla `conda` because its been the bane of my existence for as long as I've been using
it. I'm unimaginably happy to move over to a package manager that supports the kind of reproducability and git-based
version control that I'm trying to implement everywhere else in my work.

In the end, *most* of the issues I had involved, the various Esri-landia packages having requirements for versions that are
now considered outdated (like, `r-base` `4.1` instead of `4.5`)-- --which is a result of the R packages being developed by a
different team and hosted in a different area `r-universe` and `r.esri.com` instead of the `esri` `conda` channel. Those two
teams aren't developing in convert, so the protagonist's expectation that they should work seamlessly, may be unrealistic.
Unifying them within the `esri` channel would go a long way to making this process more... ...some word that's definitely not
seamless.

#### the final monologue

*And so it seemed to me, Esri-landia really wasn't the isolated monolith that we had been taught it was all of our lives. Nor*
*was it some vendor island just off the coast of a not-so-distant open-source shore. Rather, it was a piece of another whole.*
*A realm within a realm. Connected to everything else with just a few simple commands.*

*My experience could be your experience, a shared experience, with just a simple `pixi.toml`.*

I don't know if it is safe to say that I've taken this analogy as far as it'll go; however, any good story teller should know
when it is time to end the story. I am not a good story teller. 

As I imagine Jack reading this under the shade of his orchard, I imagine myself walking up to him, casually picking an orange,
and as I peel it, might say to him,

> "Please deliver us from our agony. Spare us further pain. Banish us from the loneliness of our miserable existence.
> Jack, the power has always been with you. Seize the unknown. Start using `pixi` instead of `miniconda`."\
> &emsp;&emsp;&emsp;\- a *manic* `pixi`[e] dream [feralcatcolonist]

\

Thinking back to my initial reaction about the relevance of `pixi` in Esri-landia, I realize I was perhaps too harsh. Filled with
ennui. Living an almost overwhelmingly unremarkable life. A protagonist with only a bit part in my own story. I'd like to think that
I can now see the extraordinary within the ordinary. That I've grown... ...personally. With that in mind, maybe I could amend the
introductory quote. Spark some whimsy. 

![Clerks (1994)](/img/posts/2026-10-19-clerks-monologue.png){fig-alt="An image of the FeralCatColonist superimposed on Silent Bob from Clerks (1994)"}

> You know, there's a million fine looking [package managers] in the world, dude. But they don't all bring you lasagna at work. Most of 'em just [won't solve your environment].

## further reading

### programming
- Python Enhancement Proposals on Packaging <https://peps.python.org/topic/packaging/>
- Python Packaging Authority <https://www.pypa.io/en/latest/history/>
- Miniforge, the open-source solution <https://www.fabriziomusacchio.com/blog/2025-07-03-miniforge/>
- python package manager wars <https://www.baryudin.com/blog/python-package-manager-wars-history/>
- prefix.dev blogs <https://prefix.dev/blog>
- Pixi <https://pixi.prefix.dev/latest/>
- Pixi benchmarks <https://openteams.com/engineering-blog/benchmark-python-package-managers/>

### Manic Pixie Dream Girl

- The Bataan Death March of Whimsy Case File #1: *Elizabethtown*, Nathan Rabin <https://web.archive.org/web/20140221041236/http://www.avclub.com/article/the-bataan-death-march-of-whimsy-case-file-1-emeli-15577>
- The Manic Pixie Dream Girl Project, Nathan Rabin <https://nathanrabin.substack.com/p/the-manic-pixie-dream-girl-project>
- I'm Sorry for Coining the Phrase Manic Pixie Dream Girl, Nathan Rabin <https://www.salon.com/2014/07/15/im_sorry_for_coining_the_phrase_manic_pixie_dream_girl/>
- I've Finally Made Peace with Manic pixie Dream Girl and My Place In Its Creation <https://nathanrabin.substack.com/p/ive-finally-made-peace-with-manic>
- Challenging the myth of the Manic Pixie Dream Girl <https://www.ejumpcut.org/archive/jc58.2018/WeirManicPixie/index.html>
- The Manic Pixie Dream Girl in US YA Fiction: Introducing a Narrative Model <https://doi.org/10.24877/ijyal.49>
- The Problematic (Im)Persistence of the Manic Pixie Dream Girl in Popular Culture and YA Fiction <https://doi.org/10.1080/00497878.2023.2216933>