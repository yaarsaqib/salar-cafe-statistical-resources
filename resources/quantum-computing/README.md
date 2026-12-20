# Salar Quantum — Phase 1 foundation

A dependency-free HTML prototype of the Online Internet Cafe quantum knowledge and equipment hub.

## Preview
Open index.html locally in a modern browser. It includes eight original introductory learning modules, an ideal two-qubit simulator, single-qubit probability explorer, state-vector memory calculator, hardware architecture comparison, 18 searchable equipment selection profiles, and an official-platform directory.

## Deployment
This repository is a companion learning-resource repository, not confirmed to be the production website source. Do not overwrite the WordPress site. Deploy only after identifying its source, approved publishing route and URL ownership. The intended production path is /quantum-computing/. For WordPress, adapt the markup to the existing page template, scope styles, enqueue scripts, and preserve the site's navigation, accessibility, caching and metadata conventions. Add a canonical URL only when the final live URL is verified.

## Acceptance tests
- 28 qubits at complex128: 4 GiB raw memory; 30 qubits: 16 GiB.
- 32 qubits at complex64: 32 GiB.
- Qubit theta=0 in Z basis: 100% outcome 0.
- Theta=90, phi=0 in X basis: 100% outcome +.
- Theta=90, phi=90 in Y basis: 100% outcome +i.
- H0 followed by H0 returns |00> up to floating-point error.
- Bell preset produces 50% 00 and 50% 11.
- X1 produces 01 from 00; Z0 leaves 00 unchanged.
- Gate sequence resets, is bounded to 100 operations, and probabilities remain normalized.
- Search GPU returns only matching profiles; category filter narrows results; no results are clearly indicated.
- Check keyboard navigation, mobile viewport, light/dark contrast and JS console.
- Run browser tests before production publishing.

## Product data
The 18 entries are equipment selection profiles, not live retail listings. No books, fake ASINs, unverified prices or fabricated affiliate links. Before publishing retail links verify each ASIN and product specification against authorized sources, confirm the approved site and tracking ID, disclose the affiliate relationship near links, and add a site-level required Associates disclosure. Manufacturer and cloud service references are non-affiliate unless a separate agreement exists.

## Editorial roadmap
1. Expand the eight lessons into independent, original articles with worked examples and diagrams.
2. Add a validated ASIN catalog and actual equipment comparison filters, with source and verification date.
3. Develop a processor/company directory with physical and logical qubits distinguished, dated specifications and primary sources.
4. Add noise simulation, Bloch sphere visualization, gate matrix calculations, and cloud cost estimation with current provider data.
5. Add a research index that distinguishes peer-reviewed findings, preprints and vendor announcements.
6. Integrate the hub into the site's existing navigation and relevant probability, mathematics and programming pages.

Primary references are linked in the HTML (IBM Quantum Learning, Amazon Braket documentation and NVIDIA cuQuantum).
