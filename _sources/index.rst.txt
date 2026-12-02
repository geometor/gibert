:site_title: Catalogue of Triangle Cubics

.. container:: author-overline

   semantic digital archive • mathematical catalog

============================
Catalogue of Triangle Cubics
============================

.. image:: _static/medallion.svg
   :alt: Catalogue of Triangle Cubics Medallion
   :class: repo-medallion-hero

Inspired by **Bernard Gibert**'s *Catalogue of Triangle Cubics* (CTC), this digital edition models classical pivotal, non-pivotal, and central triangle cubics as atomic, one-item-per-page symbolic constructions in exact ``SymPy`` algebra. Every curve—from the Neuberg cubic (``K001``) and Thomson cubic (``K002``) onward—is paired with calibrated vector diagrams and cross-referenced directly to Kimberling's *Encyclopedia of Triangle Centers* (`ETC`).

Catalog & Symbolic Toolkit
--------------------------

.. card:: catalog/index
   :layout: hero
   :highlights: K001 — Neuberg Cubic <catalog/K001/index>, K002 — Thomson Cubic <catalog/K002/index>

.. card:: demos/index
   :layout: hero
   :highlights: Usage & CLI Guide <usage/index>, Python API Reference <modules/index>

Key Features
------------

.. container:: home-feature-grid

   .. container:: home-feature-card

      **Exact Barycentric & Isogonal Algebra**

      Every cubic's pole, pivot, and characteristic equation is verified symbolically in ``SymPy`` with zero floating-point drift.

   .. container:: home-feature-card

      **Calibrated SVG Locus Plates**

      Each curve renders on a scalene reference triangle alongside circumcircle guides and verified Kimberling triangle centers.

   .. container:: home-feature-card

      **ETC Center Concordance**

      Poles, pivots, and distinguished points on every cubic link directly to their corresponding entries in the GEOMETOR *Encyclopedia of Triangle Centers* edition.

Reference & Project
-------------------

.. container:: home-columns

   .. container:: home-col

      .. rubric:: Scholarly Apparatus

      * :doc:`Bibliography </bibliography/index>` — Bernard Gibert's CTC archive, primary treatises, and triangle geometry references
      * :doc:`Glossary <glossary>` — Definitions of pivotal cubics, isogonal and isotomic conjugates, and barycentric invariants
      * :doc:`Catalog Index <catalog/index>` — Complete listing of cataloged ``K``-series cubics

   .. container:: home-col

      .. rubric:: About This Project

      * :doc:`About This Edition <about/index>` — Scope, symbolic architecture, and repository layout
      * :doc:`Using This Edition <usage/index>` — CLI commands, test verification, and local build workflow
      * :doc:`Research Log <log/index>`, :doc:`Changelog <changelog>` & :doc:`Connect <connect>` — Development notes and community links

.. toctree::
   :maxdepth: 2
   :hidden:

   sources/index
