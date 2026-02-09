# Costly Growing Attention in Choice Theory

This repository contains the paper **“Limited Attention in Choice Theory: Costly Growing Attention Model”**, which develops a dynamic, axiomatic model of endogenous attention allocation in choice theory.

**Authors**: Jaskaran Singh, Aryaan Bazaz, Ishir Bhardwaj  
**Affiliation**: Indraprastha Institute of Information Technology Delhi  
**Date**: November 2025  

---

## Abstract

Standard revealed-preference models assume full consideration of available alternatives. A growing literature relaxes this assumption by introducing limited attention through exogenous consideration sets. This paper introduces a **Costly Growing Attention (CGA)** model in which attention expansion is endogenous and costly.

The model characterizes choice behavior as the outcome of optimal stopping in a sequential consideration process. We provide axioms and a representation theorem linking observed choice to utility maximization under costly attention expansion. The framework unifies revealed attention, growing attention, and search-based decision models, and yields applications to platform design and self-preferencing in digital markets.

---

## Main Contributions

1. **Systematic exposition of limited attention models**
   - Formal treatment of Revealed Attention (RA) and Growing Attention (GA)
   - Clarified axioms, identification results, and representation theorems
   - Complete proof reconstructions for pedagogical and research clarity

2. **Costly Growing Attention (CGA) model**
   - Endogenous, sequential expansion of consideration sets
   - Explicit attention cost function over set expansions
   - Optimal stopping formulation with dynamic value functions
   - New behavioral axioms characterizing costly attention allocation

3. **Theoretical unification**
   - Bridges revealed preference, rational inattention, and search theory
   - Distinguishes preference distortions from attention frictions
   - Provides a dynamic foundation for attention-based choice anomalies

4. **Economic applications**
   - Platform choice architecture and list design
   - Self-preferencing and welfare losses under consumer inattention
   - Policy-relevant comparative statics via attention-cost reductions

---

## Model Overview

### Revealed Attention (RA)
- Deterministic choice with menu-dependent attention filters  
- Choice equals utility maximization over attended alternatives  
- Characterized by WARP under limited attention  

### Growing Attention (GA)
- Stochastic attention with nested consideration sets  
- Captures heterogeneity without intertemporal dynamics  
- Characterized by weak monotonicity and independence  

### Costly Growing Attention (CGA)
- Sequential attention expansion with explicit costs  
- Decision-maker chooses whether to stop or expand attention  
- Optimal stopping rule:
\[
V_t(S) = \max \left\{
u(\max(\Gamma_t(S))),
\; V_{t+1}(S) - \psi(\Gamma_{t+1}(S) \mid \Gamma_t(S))
\right\}
\]

---

## Key Axioms (CGA)

- **Cost-Justified Expansion**: Better alternatives reduce the probability of stopping early.  
- **Monotone Stopping**: Inferior choices arise only when expansion costs dominate utility gains.  
- **Independence of Irrelevant Expansions**: Relative choice probabilities among early options are invariant to later expansion costs.  

These axioms yield a representation theorem linking observed choice behavior to optimal stopping under costly attention.

---

## Applications

### Platform Design
- Ranking, defaults, and interface complexity shape attention costs  
- Platforms can steer choice without altering preferences  
- CGA allows structural analysis of attention manipulation  

### Self-Preferencing
- Explains dominance of inferior platform-owned products  
- Welfare losses arise from constrained consideration, not tastes  
- Relevant for antitrust and digital market regulation  

---

## Repository Structure

