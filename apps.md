---
title: Web App Portfolio
description: Gateway for browser-based applications and software tools developed by Numerius Engineering.
---

<section class="page-header">
  <p class="eyebrow">Web App Portfolio</p>
  <h1>Application gateway.</h1>
  <p class="lead">This section provides access to browser-based applications and software tools developed by Numerius Engineering. Apps hosted here are designed to launch directly from the site.</p>
</section>

<!--
  HOW TO ADD AN APP
  Copy an <article class="gallery-item"> block into the grid of the best-fitting category below.
  To add a category, copy a whole <section class="section-block" id="..."> block, give it a new id,
  and add a matching chip to the "Categories" list.
-->

<section class="section-block">
  <div class="section-heading">
    <p class="eyebrow">Categories</p>
    <h2>Browse by type.</h2>
  </div>
  <div class="gallery-meta">
    <a class="tag" href="#games">Games</a>
    <a class="tag" href="#calculators">Calculators</a>
    <a class="tag" href="#simulation">Simulation</a>
    <a class="tag" href="#utilities">Utilities</a>
  </div>
</section>

<section class="section-block" id="games">
  <div class="section-heading">
    <p class="eyebrow">Games</p>
    <h2>Platformers, board games, and puzzle helpers that run in the browser.</h2>
  </div>
  <div class="gallery-grid">
    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/hungry-hopper/hungry-hopper-screenshot.png' | relative_url }}" alt="Hungry Hopper title screen: a frog in a swamp with a mosquito and a beetle nearby, and on-screen touch controls">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Platformer</span>
      </div>
      <h2><a href="https://jwkunz.github.io/hungry_hopper/">Hungry Hopper</a></h2>
      <p>A swamp platformer made by the Kunzler family. You are a frog: hop, aim your tongue, and eat or stomp a bestiary of bugs and critters, swim through ponds, cut through briars, and reach the flag. It plays with the keyboard or on-screen touch buttons, in the browser and as an Android app built from the same code.</p>
      <p><a href="https://github.com/jwkunz/hungry_hopper">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/hungry_hopper/releases/latest">Android APK</a></p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/stratego/stratego-screenshot.png' | relative_url }}" alt="Stratego setup screen showing the board and army tray">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Board game</span>
      </div>
      <h2><a href="https://jwkunz.github.io/stratego/">Stratego</a></h2>
      <p>A single-player Stratego game against a computer opponent with three difficulty levels, hand-placed or randomized armies, expanded boards up to 20&times;20, and combat animations. It also ships as an offline Android app.</p>
      <p><a href="https://github.com/jwkunz/stratego">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/stratego/releases/latest">Android APK</a></p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/wordle-wizard/wordle-wizard-screenshot.png' | relative_url }}" alt="Wordle Wizard overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Rust + WASM</span>
        <span class="tag">Single-file release</span>
      </div>
      <h2><a href="https://jwkunz.github.io/wordle_wizard/">Wordle Wizard</a></h2>
      <p>A browser-based Wordle advisor with a portable single-file build and a responsive solver workflow for live gameplay support.</p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/inspector-blanque/inspector-blanque-logo.png' | relative_url }}" alt="Inspector Blanque overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Chess analysis</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Inspector_Blanque/">Inspector Blanque</a></h2>
      <p>A mobile-first chess position and game analyzer that evaluates positions and grades every move of a PGN with a local Stockfish WebAssembly engine, entirely on your device and offline. It supports PGN and FEN input and a navigable game view, in the browser and as an Android app built from the same page.</p>
      <p><a href="https://github.com/jwkunz/Inspector_Blanque">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/Inspector_Blanque/releases/latest">Android APK</a></p>
    </article>
  </div>
</section>

<section class="section-block" id="calculators">
  <div class="section-heading">
    <p class="eyebrow">Calculators</p>
    <h2>Calculators for engineering, construction, and everyday math.</h2>
  </div>
  <div class="gallery-grid">
    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/post-fix-pro/cover-overview.png' | relative_url }}" alt="Post Fix Pro overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Calculator</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Post-Fix-Pro/">Post Fix Pro</a></h2>
      <p>A Reverse Polish Notation calculator with scalar, complex, matrix, statistics, and memory tools and a small scripting language. A Rust engine compiled to WebAssembly runs behind a responsive dark-mode interface, in the browser and as an Android app built from the same code.</p>
      <p><a href="https://github.com/jwkunz/Post-Fix-Pro">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/Post-Fix-Pro/releases/latest">Android APK</a></p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/construction-calc/construction-calc-screenshot.png' | relative_url }}" alt="Construction Calc: an expression field, a result field, and a fractional precision setting">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Calculator</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Construction_Calc/">Construction Calc</a></h2>
      <p>An imperial measurement calculator for construction work that handles decimals, whole numbers, and mixed fractions, with a selectable fractional precision. It runs entirely on your device, works offline, and is available in the browser and as an Android app built from the same page.</p>
      <p><a href="https://github.com/jwkunz/Construction_Calc">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/Construction_Calc/releases/latest">Android APK</a></p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/wave-master/wave-master-screenshot.png' | relative_url }}" alt="Wave Master: panels for the medium, frequency and wavelength, and a dial for fractions of a wavelength">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Calculator</span>
      </div>
      <h2><a href="https://jwkunz.github.io/wave_master/">Wave Master</a></h2>
      <p>A surf-themed calculator that converts between frequency and wavelength for an electromagnetic wave in a physical medium, set by dielectric constant, refractive index, or percent of the speed of light. A dial gives the length and phase angle for a fraction of a wavelength, handy for phased-array spacing. It runs entirely on your device, works offline, and is available in the browser and as an Android app built from the same page.</p>
      <p><a href="https://github.com/jwkunz/wave_master">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/wave_master/releases/latest">Android APK</a></p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/web-calculators/web-calculators-screenshot.png' | relative_url }}" alt="Web Calculators landing page listing the Discrete Time Fourier Transform Viewer and the Plot and Integration Calculator">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Math</span>
        <span class="tag">Calculators</span>
      </div>
      <h2><a href="https://jwkunz.github.io/web_calculators/">Web Calculators</a></h2>
      <p>A growing collection of small calculators and viewers that run entirely in the browser, hosted on its own GitHub Pages site. It currently includes a function plotter with numerical integration and a discrete-time Fourier transform viewer.</p>
      <p><a href="https://github.com/jwkunz/web_calculators">View on GitHub</a></p>
    </article>
  </div>
</section>

<section class="section-block" id="simulation">
  <div class="section-heading">
    <p class="eyebrow">Simulation</p>
    <h2>Physics, electromagnetics, optics, and radio models you can explore interactively.</h2>
  </div>
  <div class="gallery-grid">
    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/gravitated/gravitated-screenshot.png' | relative_url }}" alt="Gravitated overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Physics game</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Gravitated/">Gravitated</a></h2>
      <p>An N-body gravity simulator with up to 12 configurable bodies, inelastic merging, rotating surfaces, centroid tracking, and a mobile-friendly controls sheet. It runs in the browser and as an Android app built from the same single page.</p>
      <p><a href="https://github.com/jwkunz/Gravitated">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/Gravitated/releases/latest">Android APK</a></p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/turbo-guacamole/turbo-guacamole-screenshot.png' | relative_url }}" alt="Turbo Guacamole overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Simulation</span>
        <span class="tag">Single-file release</span>
      </div>
      <h2><a href="https://jwkunz.github.io/turbo-guacamole/">Turbo Guacamole</a></h2>
      <p>A beach-themed browser Plinko simulator with adjustable rows, live particle motion, and histogram feedback packaged as a single-file HTML app.</p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/violet-mango/violet-mango-screenshot.png' | relative_url }}" alt="Violet Mango overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Electromagnetics</span>
        <span class="tag">Single-file release</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Violet-Mango/">Violet Mango</a></h2>
      <p>A 2.5D finite-difference time-domain electromagnetic solver that runs entirely in the browser, with drawn or imported CAD geometry, PML boundaries, near-to-far-field patterns, and field visualization.</p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/green-olive/green-olive-screenshot.png' | relative_url }}" alt="Green Olive GPS simulator overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">GNSS / DSP</span>
        <span class="tag">Static web package</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Green_Olive/">Green Olive</a></h2>
      <p>A browser-based GPS sky and signal simulator that shows which satellites are overhead from live almanac data and generates L1 C/A, L2C, and L5 baseband IQ recordings carrying real navigation message content for receiver testing.</p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/linear-lens-liner/linear-lens-liner-screenshot.png' | relative_url }}" alt="Linear Lens Liner overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Optics</span>
        <span class="tag">Single-file release</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Linear_Lens_Liner/">Linear Lens Liner</a></h2>
      <p>A browser-based planar optical design tool with interactive source, lens, and sink layout, paraxial ray tracing, FreeCAD lens export, and a Fourier-optics beam propagation calculation.</p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/rf-ranger/rf-ranger-screenshot.png' | relative_url }}" alt="RF Ranger overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">RF analysis</span>
        <span class="tag">Single-file release</span>
      </div>
      <h2><a href="https://jwkunz.github.io/RF_Ranger/">RF Ranger</a></h2>
      <p>A browser-based RF link analysis and reporting tool with map-driven workflows, persistent local workspaces, export features, and a portable single-file HTML build.</p>
    </article>
  </div>
</section>

<section class="section-block" id="utilities">
  <div class="section-heading">
    <p class="eyebrow">Utilities</p>
    <h2>Practical tools for tracking, drawing, planning, and writing code.</h2>
  </div>
  <div class="gallery-grid">
    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/count-it-up/count-it-up-screenshot.png' | relative_url }}" alt="Count It Up overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Productivity</span>
      </div>
      <h2><a href="https://jwkunz.github.io/count_it_up/">Count It Up</a></h2>
      <p>An event counter and timestamped logbook with charting, local persistence, and CSV import/export. It runs entirely on your device, works offline, and is available in the browser and as an Android app built from the same page.</p>
      <p><a href="https://github.com/jwkunz/count_it_up">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/count_it_up/releases/latest">Android APK</a></p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/gift-giver/gift-giver-screenshot.png' | relative_url }}" alt="Gift Giver overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Holiday utility</span>
        <span class="tag">Single-file release</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Gift_Giver/">Gift Giver</a></h2>
      <p>A festive Secret Santa gift-exchange generator that shuffles a list of names into a single random circle of giving, so everyone gives once and receives once, with one-click copy of the results.</p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/euclids-compass/euclids-compass-screenshot.png' | relative_url }}" alt="Euclid's Compass overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Android app</span>
        <span class="tag">Geometry</span>
      </div>
      <h2><a href="https://jwkunz.github.io/Euclids-Compass/">Euclid's Compass</a></h2>
      <p>An interactive straightedge-and-compass construction canvas with collapsing and rigid compass modes, layers, length transport, equality checks, and touch support. It runs in the browser and as an Android app built from the same single page.</p>
      <p><a href="https://github.com/jwkunz/Euclids-Compass">View on GitHub</a> &middot; <a href="https://github.com/jwkunz/Euclids-Compass/releases/latest">Android APK</a></p>
    </article>

    <article class="gallery-item">
      <img class="gallery-image" src="{{ '/assets/portfolio/py-whole/py-whole-logo.png' | relative_url }}" alt="Py-Whole overview">
      <div class="gallery-meta">
        <span class="tag">Web app</span>
        <span class="tag">Python notebooks</span>
        <span class="tag">Static web package</span>
      </div>
      <h2><a href="https://jwkunz.github.io/py_whole/">Py-Whole</a></h2>
      <p>An offline browser notebook workbench with Pyodide-backed Python execution, project files, package loading, and a static web deployment package split across normal served files.</p>
    </article>
  </div>
</section>
