power-pptx
==========

.. image:: docs/_static/img/power-pptx-readme-banner.png
   :alt: power-pptx: Build slides that fit.

|PyPI| |PyPI - Python Versions| |CI| |License| |Documentation|

.. |PyPI| image:: https://img.shields.io/pypi/v/power-pptx.svg
   :target: https://pypi.org/project/power-pptx/
   :alt: PyPI

.. |PyPI - Python Versions| image:: https://img.shields.io/pypi/pyversions/power-pptx.svg
   :target: https://pypi.org/project/power-pptx/
   :alt: Python 3.10 – 3.15

.. |CI| image:: https://github.com/CodeHalwell/power-pptx/actions/workflows/ci.yml/badge.svg
   :target: https://github.com/CodeHalwell/power-pptx/actions/workflows/ci.yml
   :alt: CI status

.. |License| image:: https://img.shields.io/badge/license-MIT-blue.svg
   :target: https://github.com/CodeHalwell/power-pptx/blob/master/LICENSE
   :alt: MIT License

.. |Documentation| image:: https://img.shields.io/badge/docs-codehalwell.github.io%2Fpower--pptx-blue.svg
   :target: https://codehalwell.github.io/power-pptx/
   :alt: Documentation

**PowerPoint decks from Python, that actually fit.**

*power-pptx* is the actively-maintained fork of the excellent
`python-pptx`_ library by `Steve Canny`_, picking up where the upstream's
1.0.2 release left off. It is a Python library for creating, reading,
and updating PowerPoint files: presentations (.pptx), templates (.potx)
and slide shows (.ppsx).

+----------------+----------------------------------------------------------+
| **Package**    | ``power-pptx`` on PyPI (imports as ``power_pptx``)       |
+----------------+----------------------------------------------------------+
| **Python**     | 3.10 – 3.15                                              |
+----------------+----------------------------------------------------------+
| **License**    | MIT                                                      |
+----------------+----------------------------------------------------------+
| **Docs**       | https://codehalwell.github.io/power-pptx/                |
+----------------+----------------------------------------------------------+
| **Guides**     | `Getting started`_ · `Advanced usage`_ ·                 |
|                | `Coding agents`_ · `API reference`_                      |
+----------------+----------------------------------------------------------+
| **Source**     | https://github.com/CodeHalwell/power-pptx                |
+----------------+----------------------------------------------------------+

.. _`Getting started`: https://codehalwell.github.io/power-pptx/getting-started/
.. _`Advanced usage`: https://codehalwell.github.io/power-pptx/advanced/space-aware-authoring/
.. _`Coding agents`: https://codehalwell.github.io/power-pptx/agents/
.. _`API reference`: https://codehalwell.github.io/power-pptx/api/

A typical use is generating a PowerPoint presentation from dynamic
content such as a database query, an analytics output, an LLM payload,
or a JSON spec — and downloading the generated .pptx file. It runs on
any Python-capable platform (macOS, Linux, Windows) and does not
require Microsoft PowerPoint to be installed or licensed.

**Why this fork exists: space-aware authoring.**  The headline
proposition is that text doesn't overflow its container and shapes
don't slide off the edges of the slide. Three layered tools catch many
common layout errors; rendering and visual review complete the quality check:

1. ``TextFrame.fit_text(...)`` measures with Pillow font metrics and
   bakes a fitting size into the XML *before* save, wrapping where
   PowerPoint and LibreOffice wrap (including Chinese, Japanese and
   Korean text).
2. ``text_frame.auto_size = MSO_AUTO_SIZE.TEXT_TO_FIT_SHAPE`` lets
   PowerPoint shrink at render time as a fallback.
3. ``slide.lint()`` catches what slipped through, measuring text with
   the same engine; ``auto_fix()`` (or the one-call ``slide.tidy()``)
   nudges off-slide shapes back inside and makes overflowing text fit.
   ``power-pptx lint`` runs the same checks on saved decks in CI.

Reach for power-pptx whenever the deck is generated dynamically and
has to look right without manual cleanup.

Modern web-style decks
----------------------

Use styled HTML as a visual specification, preserve it through browser capture,
or combine editable native content with SVG and captured visuals. The
``examples/modern_gallery/`` source suite builds eight decks / 32 slides:
product dashboards, dark developer tools, editorial pages, research, finance,
glass interfaces, commerce, and bold posters. Its builder validates structure,
round-trip fidelity, and every rendered page, then creates a local preview
gallery. CI retains the rendered output for visual review.

See ``examples/modern_gallery/README.md`` for the reproducible build and the
bundled skill's ``modern-slide-design.md`` / ``content-embedding.md`` guides
for agent authoring workflows and editability choices.

Measured ``Row``, ``Column``, ``Card``, ``Badge``, and ``MetricTile`` components
create editable layouts with padding, gaps, and constrained typography.
``from_html(..., mode="hybrid")`` rebuilds explicitly annotated text, charts,
and tables as native objects while capturing complex CSS. Plotly supports
``backend="browser"`` and automatic fallback from Kaleido.

Review an existing deck or HTML source with the installed command::

    power-pptx review deck.pptx --out-dir review
    power-pptx review brief.html --mode hybrid --out-dir review
    power-pptx review one.pptx two.pptx --out-dir batch

It generates PDF, every slide PNG, contact sheets, packaged schema/round-trip
validation, optional browser differences, and a local gallery. Inspect all
slides and record visual findings. ``examples/authoring_workflows/`` contains
three complete decks using these APIs; the bundled skill's
``authoring-workflows.md`` documents the annotation contract and limitations.

Gate saved decks in CI with the layout linter; the exit status is 1 when an
issue at or above ``--fail-on`` is found and 2 when a deck cannot be read::

    power-pptx lint build/*.pptx --fail-on warning
    power-pptx lint deck.pptx --format sarif > lint.sarif
    power-pptx lint deck.pptx --fix --output tidied.pptx

Installation
------------

Install from PyPI::

    pip install power-pptx

Then in Python::

    from power_pptx import Presentation

The 2.0 release renamed the importable package from ``pptx`` to
``power_pptx`` so that ``power-pptx`` and the upstream ``python-pptx``
distribution can be installed side-by-side without colliding on the
top-level ``pptx`` module. To migrate code from ``power-pptx`` 1.x or
``python-pptx`` 1.0.2, replace ``pptx`` with ``power_pptx`` in your
imports.

Optional dependencies:

* ``pip install 'power-pptx[embedding]'`` — HTML and SVG adapters.
  Run ``python -m playwright install chromium`` for HTML capture;
  ``[html]`` and ``[svg]`` extras are also available separately.
* ``cairosvg`` — install only if you want ``add_svg_picture(...)`` to
  auto-rasterise the PNG fallback.
* ``pyyaml`` — install only if you want ``DesignTokens.from_yaml``.
* ``soffice`` or ``libreoffice`` (LibreOffice) on PATH — required for
  ``Presentation.render_thumbnails()`` and ``power-pptx review``.
* ``pdftoppm`` (Poppler) or ``pypdfium2`` — splits the PDF LibreOffice
  exports into one PNG per slide.  Every render goes through PDF; without
  either, only one-slide decks can be rendered.
* ``pip install 'power-pptx[review]'`` — PDFium for the installed review
  command when Poppler is unavailable; LibreOffice is still required.

Agent skill
-----------

Install the skill for Claude Code, Codex, or another supported agent with
the `skills CLI <https://github.com/vercel-labs/skills>`_ (requires Node.js)::

    npx skills add CodeHalwell/power-pptx --skill power-pptx

That command installs the skill and its references, not the Python library.
Install the library in the environment that runs your deck scripts with
``python -m pip install power-pptx``.

The Python package also bundles the skill. If you already installed the
package and use Claude Code, you can install its bundled copy without
Node.js::

    python -m power_pptx.skill install

This copies ``SKILL.md`` and the ``references/`` directory into
``~/.claude/skills/power-pptx/``.  Claude Code (and any compatible
Claude Agent SDK harness) will pick it up automatically the next time
it starts.

Other useful commands::

    # Print the skill source path inside the installed package
    python -m power_pptx.skill path

    # Install into a custom directory (``--target PATH`` and a bare PATH
    # are equivalent)
    python -m power_pptx.skill install --target /path/to/skills/power-pptx
    python -m power_pptx.skill install /path/to/skills/power-pptx

    # Refuse to overwrite an existing install
    python -m power_pptx.skill install --no-overwrite

The target is the skill's own directory (the one that will hold
``SKILL.md``), not the ``skills/`` directory around it.  Re-running the
command replaces a previous install of the skill; a target that is a
file, or a non-empty directory that is not a power-pptx skill install,
is left untouched and the command exits with an error.

The skill documents the headline space-aware-authoring workflow, the
``BBox`` value object, the one-call ``add_text`` / ``add_arrow``
helpers, the HTML/SVG embedding workflow, the diagram recipes (``horizontal_pipeline``,
``hub_and_spoke``, ``cycle``, ``decision_tree``,
``comparison_columns``), and focused reference docs covering
effects, animations, transitions, theming, charts, tables, 3D,
SmartArt, and rendering.  It also includes an *anti-patterns* section
calling out the mistakes LLMs commonly make (mis-comparing wrapper
objects, assuming ``add_connector`` puts an arrowhead on the line,
sizing a diagram to a broken picture's bbox rather than its enclosing
card, …).

Quick start
-----------

A minimal end-to-end deck-generation pattern::

    from power_pptx import Presentation, BBox, audit
    from power_pptx.diagrams import horizontal_pipeline
    from power_pptx.util import Inches

    prs = Presentation()
    slide = prs.slides.add_slide(prs.slide_layouts[5])
    slide.shapes.title.text = "Pipeline overview"

    horizontal_pipeline(
        slide,
        BBox.from_inches(0.5, 2.5, 9, 2.2),
        steps=["Extract", "Classify", "Enrich", "Output"],
        accent="#0B5CFF",
    )

    slide.shapes.add_text(
        BBox.from_inches(0.5, 5.5, 9, 1),
        text="Four-stage data pipeline.",
        align="center", size_pt=14, color="#666666",
    )

    # Lint + safe auto-fixes
    slide.tidy()

    # Optional: full-deck audit
    print(audit(prs).markdown())

    prs.save("out.pptx")

What's new in the fork
----------------------

The fork extends the 1.0.2 surface with features the upstream roadmap
did not cover.  All additions are drop-in compatible — existing
scripts keep working — and every new feature ships with a round-trip
regression test.

* **HTML as a design reference** — ``compose.from_html("deck.html")``
  captures one ``[data-slide]`` section per slide with fonts, local assets,
  inline SVG, and browser CSS intact. ``add_html_figure`` captures a
  selected element into an existing slide. The bundled skill explains
  how agents can preserve the same design with editable native objects,
  embedded vector assets, or a hybrid. Browser captures are static pictures;
  text is also copied to speaker notes when composing a deck. See
  ``examples/html_embedding/`` for captured and native companion decks.

* **Space-aware authoring** — ``TextFrame.fit_text`` bakes a fitting
  size before save; ``auto_size`` flags shrink at render time; the
  layout linter reports text overflow / off-slide shapes /
  collisions.  Three-tier safety so generated decks look right
  without manual cleanup.

* **Slide and deck management (v2.15)** — ``prs.slides.remove(slide)``
  deletes a slide with its links, section entry and notes;
  ``prs.slides.duplicate(slide)`` adds an independent copy;
  ``slide.hidden = True`` hides one from the show.  ``prs.slide_show``
  holds the *Set Up Slide Show* settings (loop until Esc, kiosk mode,
  timings); ``prs.set_slide_size(w, h, fit=True)`` fits an LED-wall size
  inside PowerPoint's 1–56 inch limits.  Templates (``.potx``) and slide
  shows (``.ppsx``) open and save, and a file that is not a readable
  package raises ``InvalidPackageError``.

* **Specs you did not write (v2.15)** — ``from_spec(spec, safe=True,
  base_dir=...)`` keeps every file a spec names inside one folder and
  captures HTML with the network blocked (``allow_network=False``, also on
  ``from_html`` and the HTML/Plotly figure adapters).  Bad content raises
  ``SpecError``, whose message starts with where the value is
  (``slides[2].kpis[0]: ...``) instead of the slide being dropped or mangled.

* **Measurement that holds in a container (v2.14)** —
  ``power_pptx.text.register_font_dir("assets/fonts")`` (or
  ``POWER_PPTX_FONT_DIRS``) measures with fonts shipped next to your code,
  with nothing installed system-wide. Native ``TextBlock`` components measure
  ``letter_spacing``, ``weight`` and ``case``; ``DataTable`` measures row
  heights and truncates cells; ``Column(fill_last=True)`` and the
  ``RaggedEdge`` lint rule keep side-by-side cards on one bottom edge.
  ``render_slides(font_dirs=...)`` / ``power-pptx review --font-dir`` give
  LibreOffice the same fonts, and ``SOURCE_DATE_EPOCH`` makes builds
  byte-identical.

* **Geometry and convenience helpers (v2.8)** — first-class
  ``BBox`` value object with ``inset`` / ``split_h`` / ``split_v`` /
  ``grid`` / ``contains`` / ``intersection``.  One-call
  ``slide.shapes.add_text(bb, text=..., color="#0B5CFF",
  align="center")`` collapses the historical seven-line styling
  ritual.  Hex-string shortcuts (``shape.fill_hex("#0B5CFF")``,
  ``shape.line_hex(...)``).  ``shape.set_text_preserving_format(new)``
  for templated placeholders.

* **Real arrows** —
  ``slide.shapes.add_arrow(start=a, end=b, head="triangle",
  color="#0B5CFF", inset_pt=6)`` produces a connector with an
  arrowhead and auto-routed endpoints (mid-edge of target shape,
  pulled back by ``inset_pt``).  No XML required.

* **Diagram recipes** — ``horizontal_pipeline``, ``vertical_pipeline``,
  ``hub_and_spoke``, ``cycle``, ``decision_tree``,
  ``comparison_columns`` from ``power_pptx.diagrams`` cover ~80% of
  architecture-deck patterns.  Each takes a slide, a ``BBox``, and a
  content spec.

* **Picture and slide helpers** — ``picture.replace_with(builder,
  padding=...)`` deletes a broken / sub-quality picture and calls a
  builder in its place.  ``picture.enclosing_container()`` finds the
  surrounding card so the rebuild fills the right area.
  ``slide.tidy()`` is the one-call lint + safe auto-fix.
  ``slide.find_empty_region(...)`` returns an unused area for
  greenfield placement.

* **Whole-deck audit** — ``power_pptx.audit(prs)`` returns an
  ``AuditReport`` with lint issues, broken pictures, empty slides,
  uncommon-font warnings, and oversized-picture warnings.  Markdown
  output for chat replies.

* **Visual effects** — outer shadow, glow, soft edges, blur, and
  reflection exposed as non-mutating proxies on every shape;
  alpha-tinted colours (``RGBColor.alpha``); gradient fills with
  ``linear`` / ``radial`` / ``rectangular`` / ``shape`` kinds and
  mutable stops; line ends, caps, joins, and compound lines.

* **Animations and transitions** — preset entrance / exit / emphasis
  effects; motion-path presets; per-paragraph reveal; sequencing
  context manager; per-slide and deck-wide transitions including
  Morph and the other ``p14:`` extension transitions.

* **JSON authoring** — ``power_pptx.compose.from_spec(...)`` builds a
  deck from a JSON-shaped spec; ``import_slide`` and
  ``apply_template`` cover cross-presentation operations.

* **Theme reader and writer** — read theme colours and fonts; write
  fresh ``<a:srgbClr>`` values into the clrScheme; apply a theme
  imported from a ``.potx``.

* **Picture effects** — transparency, brightness, contrast, recolor
  (grayscale, sepia, washout, black-and-white, duotone); native SVG embedding with
  PNG fallback.

* **Design-system layer** — ``DesignTokens`` (palette, typography,
  shadows, radii, spacings) loadable from a dict, YAML, or a
  ``.pptx``; a token-resolving ``shape.style`` facade; ``Grid`` /
  ``Stack`` layout primitives; opinionated slide recipes
  (``title``, ``bullet``, ``kpi``, ``quote``, ``image_hero``,
  ``section_divider``, ``chart``, ``table``, ``code``, ``timeline``,
  ``comparison``, ``figure``) that fit their text at build time and raise
  rather than overflow; a starter pack of three example token sets.

* **Shape-level building blocks** — ``add_kpi_card``,
  ``add_progress_bar``, ``add_gauge``, ``add_status_pill``,
  ``add_stat_strip``, ``add_article_card``: token-driven cards that
  return small dataclasses exposing the constituent shapes for
  further tweaks.

* **Charting** — chart palette presets independent of
  ``chart_style``; ten quick-layout presets; per-series gradient
  and pattern fills.

* **3D primitives and SmartArt text substitution** — bevel and
  extrusion via ``shape.three_d``;
  ``slide.smart_art[i].set_text([...])``.

* **Slide thumbnails** — ``Presentation.render_thumbnails()`` or
  ``power_pptx.render.render_slides(prs, slides=[0, 1, 2],
  name_template="slide-{:02d}.png")`` shells out to LibreOffice for
  PNG previews.

See ``HISTORY.rst`` for the full changelog and ``ROADMAP.md`` for the
broader plan.

Attribution
-----------

This project is a fork of `scanny/python-pptx`_, originally created and
maintained by Steve Canny under the MIT License. The original
copyright notice is preserved in ``LICENSE``. Sincere thanks to Steve
and to all the upstream contributors whose work this project builds
on.

The fork was created to continue development of features the upstream
roadmap did not cover (notably effects, transitions, animations, theme
customization, and a higher-level design layer).  See ``HISTORY.rst``
for the divergence point and changelog from there forward.

This project is **not** affiliated with or endorsed by Microsoft.
"PowerPoint" is a trademark of Microsoft Corporation; it is used here
only descriptively to identify the file format the library reads and
writes.

Documentation
-------------

**Project site:** https://codehalwell.github.io/power-pptx/ — the
Astro/React documentation site (source in ``site/``) with the
`Getting started`_ guide, `Advanced usage`_ walkthroughs, a guide to
`Coding agents`_ (the bundled Claude Code skill), and the full
`API reference`_.

The Sphinx documentation lives under ``docs/`` and covers both the
inherited 1.0.2 API and every feature added by the fork.  Browse
`examples with screenshots`_ to get a quick idea what you can do.

The bundled Claude Code skill (``python -m power_pptx.skill install``)
is the most up-to-date entry point for using the post-fork APIs.

.. _`python-pptx`:
   https://github.com/scanny/python-pptx
.. _`scanny/python-pptx`:
   https://github.com/scanny/python-pptx
.. _`Steve Canny`:
   https://github.com/scanny
.. _`examples with screenshots`:
   https://python-pptx.readthedocs.org/en/latest/user/quickstart.html
