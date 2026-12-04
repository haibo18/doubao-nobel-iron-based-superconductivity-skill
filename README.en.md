# Iron-based high-Tc superconductivity and unconventional pairing

- Date: 2026-12-04 10:09 (Asia/Shanghai)
- Field: Physics
- Status: Open — formal statement, NOT proved

## Background

Superconductivity is the disappearance of electrical resistance below a critical temperature together with the Meissner diamagnetic response. Conventional low-temperature superconductors are explained by BCS theory through electron-phonon coupling; the cuprate high-temperature superconductors (discovered in 1986; Bednorz and Müller received the 1987 Nobel Prize in Physics) showed that unconventional, non-phonon mechanisms exist, but their mechanism remains not fully settled.

In 2006, the team led by Hideo Hosono at the Tokyo Institute of Technology reported superconductivity near 4 K in lanthanum iron phosphide (LaFePO). In February 2008, the same team reported in the Journal of the American Chemical Society that fluorine-doped lanthanum iron arsenide, LaFeAsO1-xFx, reaches a superconducting transition temperature near 26 K. Iron is a typical magnetic element whose local moments were expected to break Cooper pairs, so superconductivity in an iron-containing system surprised the condensed-matter community and sparked worldwide research.

In March 2008, the group of Xianhui Chen at the University of Science and Technology of China measured a transition temperature near 43 K in the SmO1-xFxFeAs system at ambient pressure; independently, the groups of Nanlin Wang and Genfu Chen at the Institute of Physics, Chinese Academy of Sciences measured near 41 K in CeFeAs(O,F). Both results exceeded the conventional McMillan limit (about 40 K), establishing iron-based materials as a second family of high-temperature superconductors alongside the cuprates. The group of Zhongxian Zhao then prepared a series of materials through light-rare-earth substitution and high-pressure synthesis, reaching transition temperatures above 50 K and a record near 55 K in a pressurized samarium system.

Several crystal families followed: the 1111 oxypnictides (RFeAsO1-xFx), the 122 alkaline-earth iron arsenides (AEFe2As2), the 111 alkali-metal iron arsenides (AFeAs), and the 11 iron chalcogenides (FeSe/FeTe). Experiments show layered FeAs/FeSe conducting planes, antiferromagnetic order in the parent compounds, superconductivity emerging as magnetic order is suppressed by doping or pressure, an electronic nematic phase, and multiband strongly correlated behavior. Antiferromagnetic spin fluctuations are the leading candidate pairing mediator; the leading candidate order parameter is a sign-reversing extended s-wave (often called s±, with a sign change between Fermi-surface sheets), distinct from the d-wave symmetry of the cuprates. A 2008 Physical Review Letters paper (PRL 101, 057003) proposed a sign-reversing unconventional order parameter between Fermi-surface sheets in LaFeAsO1-xFx.

The 2013 China State Natural Science Award First Prize was granted for the discovery of iron-based high-temperature superconductors above 40 K and studies of their basic physical properties; principal contributors included Zhongxian Zhao, Xianhui Chen, Nanlin Wang, Haihu Wen, and Zhong Fang.

## Proposition

The core open problem: can a unified theory built from microscopic electron-magnetic interactions quantitatively predict the phase diagram, optimal doping, critical temperature, and gap (order-parameter) structure of iron-based superconductors, and distinguish the applicability of s±, s++, nodal s-wave, d-wave, and multicomponent states across materials?

The formal statement is given only as a placeholder proposition (see `candidateStatement` in Topic.lean): for a given lattice, doping, and pressure, determine the correspondence between superconducting pairing symmetry, pairing mediator, and gap anisotropy. No provable mathematical conclusion is supplied in this repository.

## Expected Contribution

- Theory: clarifying the unconventional pairing mechanism would provide a key test for superconductivity in multiband strongly correlated electron systems, and may feed back to other unconventional systems such as cuprates and heavy-fermion materials.
- Materials and devices: iron-based superconductors offer high upper critical fields, moderate anisotropy, and improving critical current densities, with potential for high-field magnets, superconducting tapes and wires, and thin-film devices; FeSe-based films and interface engineering are explored to enhance the transition temperature in new structures.
- Processing: materials exploration involves solid-state sintering and single-crystal growth, fluorine doping, oxygen vacancies, isovalent substitution, high-pressure synthesis, epitaxial thin-film growth, and intercalation chemistry.

## Limits and Risks

- The pairing mechanism and order-parameter symmetry are not settled; gap structures differ across families and samples, and some conclusions are limited by sample quality and measurement precision.
- Existing theories are mostly phenomenological or model-level; reliable first-principles prediction of the critical temperature of new materials remains out of reach.
- Engineering applications are constrained by material brittleness, joint and wire forming, critical current, and AC losses; laboratory performance does not equal mass-produced device performance.
- This repository selects a topic based on public research heat and influence; it does not predict a Nobel Prize outcome and does not represent original research results.

## References

- Chinese Academy of Sciences: The Chinese team in iron-based superconductivity, https://www.cas.cn/zt/hyzt/2013gjkxjsjldh/mtbd/201401/t20140117_4024411.html
- USTC News (Science and Technology Daily): Why iron-based high-Tc superconductivity research is associated with Chinese scientists, https://news.ustc.edu.cn/info/1056/68433.htm
- USTC News (China Science Daily): Chronicle of Chinese research on iron-based superconductivity, https://news.ustc.edu.cn/info/1056/68421.htm
- USTC News (People's Daily): The Chinese breakthrough in iron-based superconductivity, https://news.ustc.edu.cn/info/1056/68389.htm
- People's Daily Online: Sitting through the cold bench of basic research, http://www.people.com.cn/24hour/n/2014/0112/c25408-24091671.html
- Hosono, Iron-Based Superconductors: A Decade of Materials, Magnetism, and Mechanisms, arXiv:2607.11355, https://arxiv.org/html/2607.11355
- Recent advances in iron-based superconductors toward applications, arXiv:1710.08574, https://arxiv.org/pdf/1710.08574
- Unconventional Superconductivity with a Sign Reversal in the Order Parameter of LaFeAsO1-xFx, PRL 101, 057003 (2008), https://discovery.researcher.life/download/article/34d83f5306c0343bb0015497fa8b325e/full-text

## Repository Structure

- `README.md`: Chinese summary (this file's counterpart)
- `README.en.md`: English summary, aligned section by section with the Chinese README
- `Topic.lean`: Lean 4 open-proposition stub (`sorry`, proof not completed)
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`
- `lean-toolchain`: pinned toolchain `leanprover/lean4:v4.37.0-rc1`
- `.gitignore`: ignores build artifacts and manifest files
- `CHANGELOG.md`: version changelog (bilingual)

## Honesty Boundary

- "Potential laureate" is a topic judgment based on public research heat, influence, and existing recognition; it is not a prediction of a prize outcome and does not represent original research results.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; `lake build` is not guaranteed to pass. The `sorry` in `Topic.lean` marks an open goal and does not mean a completed proof.
- This repository stores no credentials, tokens, or passwords; such information is not written into files or commit messages.

## License

Apache-2.0. See the license statement in the repository; literature copyrights belong to their original authors and sources.
