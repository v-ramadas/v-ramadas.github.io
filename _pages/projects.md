---
layout: page
title: projects
permalink: /projects/
description: Selected research and course projects.
nav: true
nav_order: 3
---

<style>
  .proj { display: flex; gap: 1.25rem; align-items: flex-start; margin-bottom: 1.75rem; }
  .proj-thumb { flex: 0 0 170px; }
  .proj-thumb img { width: 100%; height: auto; border: 1px solid var(--global-divider-color); border-radius: 4px; background: #fff; }
  .proj-thumb .proj-icon { display: flex; align-items: center; justify-content: center; height: 110px; font-size: 3.5rem;
    color: var(--global-theme-color); border: 1px solid var(--global-divider-color); border-radius: 4px; }
  .proj-body h3 { font-size: 1.1rem; margin: 0 0 0.25rem; }
  .proj-body .proj-meta { font-size: 0.85rem; color: var(--global-text-color-light); margin-bottom: 0.4rem; }
  .proj-body p { margin-bottom: 0.4rem; }
  .proj-links a { margin-right: 0.35rem; }
  @media (max-width: 576px) { .proj { flex-direction: column; } .proj-thumb { flex-basis: auto; width: 60%; } }
</style>

## Research Infrastructure

<div class="proj">
  <div class="proj-thumb"><img src="{{ '/assets/img/projects/gap.png' | relative_url }}" alt="GAP methodology: run each app on a real GPU and in gem5, then match profiler metrics against gem5 stats"></div>
  <div class="proj-body">
    <h3>GAP: Correlating gem5's GPU Models with Real Hardware</h3>
    <div class="proj-meta">HAL, UW–Madison · 2023–2024</div>
    <p>
      GAP measures how closely gem5's AMD GPU models track real silicon. It runs the same applications on a real GPU and in gem5,
      matches hardware profiler counters against simulator statistics, and produces a per-application comparison. We used it to find and
      fix modeling gaps, bringing gem5's GPU models to within 1% of AMD Vega 20, MI200, and MI300 accelerators.
    </p>
    <div class="proj-links">
      <a class="btn btn-sm z-depth-0" role="button" href="https://research.cs.wisc.edu/hal/papers/vramadas-yarch24-GAP.pdf">Paper (YArch '24)</a>
      <a class="btn btn-sm z-depth-0" role="button" href="https://research.cs.wisc.edu/hal/papers/gem5Workshop23-gpuModelAccuracy.pdf">Paper (gem5 '23)</a>
      <a class="btn btn-sm z-depth-0" role="button" href="https://www.gem5.org/assets/files/workshop-isca-2023/slides/closing-the-gap.pdf">Slides</a>
    </div>
  </div>
</div>

<div class="proj">
  <div class="proj-thumb"><div class="proj-icon" aria-hidden="true"><i class="fa-solid fa-floppy-disk"></i></div></div>
  <div class="proj-body">
    <h3>Checkpointing Real GPU Workloads for gem5 with CRIU</h3>
    <div class="proj-meta">HAL, UW–Madison · 2024–present</div>
    <p>
      Large ML workloads can take weeks of simulation just to reach their interesting regions. This project uses CRIU (Checkpoint/Restore In
      Userspace) and AMD's ROCm stack to capture the state of an application running on a real GPU, then restores that checkpoint in gem5 so
      simulation starts directly at the region of interest.
    </p>
    <div class="proj-links">
      <a class="btn btn-sm z-depth-0" role="button" href="https://research.cs.wisc.edu/hal/papers/vramadas-oscar24-gem5GPUFS.pdf">Paper (OSCAR '24)</a>
    </div>
  </div>
</div>

<div class="proj">
  <div class="proj-thumb"><div class="proj-icon" aria-hidden="true"><i class="fa-solid fa-memory"></i></div></div>
  <div class="proj-body">
    <h3>CacheSim: A Multicore Cache Hierarchy Simulator</h3>
    <div class="proj-meta">2026</div>
    <p>
      A standalone cache simulator for studying LLC block sizes and replacement policies on graph workloads. It runs from stored ChampSim or
      Pin traces, or live under Intel Pin, simulating each application thread on its own core as the program executes. It models private L1D
      and L2 caches with a shared LLC, a timing model that includes a port of Sniper's DRAM queue models, and replacement policies from LRU
      and SRRIP/DRRIP to SHiP, Hawkeye, P-OPT, and Belady's optimal.
    </p>
    <div class="proj-links">
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/CacheSim/tree/multicore">Code</a>
    </div>
  </div>
</div>

## Systems

<div class="proj">
  <div class="proj-thumb"><img src="{{ '/assets/img/projects/wisc-afs.png' | relative_url }}" alt="Plot of which client's write wins as one client's close is delayed"></div>
  <div class="proj-body">
    <h3>wiscAFS: An AFS-like Distributed File System</h3>
    <div class="proj-meta">CS 739, UW–Madison · Spring 2023 · with Deep Machchhar and Varun Kaundinya</div>
    <p>
      A client/server file system built on FUSE with gRPC. Clients cache whole files locally and write them back on close, giving
      close-to-open consistency with last-writer-wins semantics. We evaluated it with Filebench and used fault injection (reordered and
      lost writes) to study durability across crashes.
    </p>
    <div class="proj-links">
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/wisc-AFS">Code</a>
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/wisc-AFS/blob/main/report.pdf">Report</a>
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/wisc-AFS/blob/main/slide.pdf">Slides</a>
    </div>
  </div>
</div>

<div class="proj">
  <div class="proj-thumb"><img src="{{ '/assets/img/projects/wisc-raft.png' | relative_url }}" alt="Plot of system availability versus mean time between leader failures"></div>
  <div class="proj-body">
    <h3>wiscRaft: A Replicated Key-Value Store on Raft</h3>
    <div class="proj-meta">CS 739, UW–Madison · Spring 2023 · with Deep Machchhar and Selvaraj Anandaraj</div>
    <p>
      A replicated database built on the Raft consensus protocol in C++ and gRPC. Followers overlap log execution with communication to hide
      slow (straggler) replicas, and clients automatically find the new leader after a failure. We measured latency, throughput, and
      availability under leader crashes on a three-node CloudLab cluster.
    </p>
    <div class="proj-links">
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/wisc-raft">Code</a>
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/wisc-raft/blob/main/report.pdf">Report</a>
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/wisc-raft/blob/main/CS739%20P2.pdf">Slides</a>
    </div>
  </div>
</div>

<div class="proj">
  <div class="proj-thumb"><img src="{{ '/assets/img/projects/wisc-dsm.png' | relative_url }}" alt="Plot of total access time versus percentage of writes for random accesses"></div>
  <div class="proj-body">
    <h3>wiscDSM: Distributed Shared Memory</h3>
    <div class="proj-meta">CS 739, UW–Madison · Spring 2023 · with Deep Machchhar and Selvaraj Anandaraj</div>
    <p>
      A page-based shared memory service spanning multiple machines. Accesses to pages a node doesn't hold trigger a page fault, which a
      handler resolves through a directory service that tracks every page as exclusive, shared, or invalid. This keeps cached copies coherent
      and gives clients sequential consistency.
    </p>
    <div class="proj-links">
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/wisc-DSM">Code</a>
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/wisc-DSM/blob/main/CS739%20P3.pdf">Report</a>
    </div>
  </div>
</div>

## Physics

<div class="proj">
  <div class="proj-thumb"><div class="proj-icon" aria-hidden="true"><i class="fa-solid fa-atom"></i></div></div>
  <div class="proj-body">
    <h3>Neutral-Atom Quantum Processor Simulator</h3>
    <div class="proj-meta">2024</div>
    <p>
      A pulse-level simulator of a quantum processor that uses cesium neutral atoms as qubits. It models how control pulses interact with the
      atoms to implement RX, RZ, and CZ gates, can serve as a Qiskit backend to run quantum circuits, and measures gate fidelity with
      randomized benchmarking. Built with QuTiP and Qiskit.
    </p>
    <div class="proj-links">
      <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/v-ramadas/neutral-atom-qubit-processor">Code</a>
    </div>
  </div>
</div>
