---
title: "Software"
description: "Selected software projects by Moritz Althaus."
---

## Software

<ul class="clean">
  <li>
    <a class="item-title" href="https://aleph-alpha.com/en/blog/model-training-as-code/">savanna</a>
    <p class="item-desc">Our Model Factory at Aleph Alpha. This is where agents and humans collaborate to train Kolibri.</p>
  </li>
  <li>
    <a class="item-title" href="https://github.com/Aleph-Alpha/pharia-engine">pharia-engine</a>
    <p class="item-desc">Back in the days, Aleph Alpha was trying to offer developer tooling for AI engineers. PhariaEngine was our (quite unique) approach - it allowed people to execute Skills (sic), small WASM modules written in Python that could call inference and interact with tools. It never really caught on, but it was the last year before Claude, and we had a blast working on it. We mostly worked in the mob, and guided by <a href="https://github.com/pacman82">@pacman82</a> there was no way not to learn about the value of going incremental, TDD and domain driven design. I also gave a <a href="https://www.youtube.com/watch?v=_MuCOm9Ebk8">PyCon DE talk</a> about it.</p>
  </li>
  <li>
    <a class="item-title" href="https://github.com/moldhouse/hexagonal-fastapi">hexagonal-fastapi</a>
    <p class="item-desc">A small project over the Christmas break, accompanying the <a href="/posts/hexagonal-fastapi/">Hexagonal FastAPI</a> post.</p>
  </li>
  <li>
    <a class="item-title" href="https://github.com/electronicvisions/jaxsnn">jaxsnn</a>
    <p class="item-desc">Event-driven simulation and gradient estimation for spiking neural networks in JAX, targeting the BrainScaleS-2 analog neuromorphic chip. This was my master thesis project, and it's still being used in the group. I enjoyed working with Jax.</p>
  </li>
  <li>
    <a class="item-title" href="https://github.com/moldhouse/score-rs">score-rs</a>
    <p class="item-desc">I brought this code to my software engineering interview at Aleph Alpha and still wonder how I got in. It presents a solution to an interesting problem: How do you assign a distance to a glider flight? Out of up to tens of thousands of GPS fixes, we pick the 7 that maximize the straight distance between them. I spent days optimizing for speed and memory - a single Claude prompt was able to improve both by almost a factor of 5.</p>
  </li>
</ul>
