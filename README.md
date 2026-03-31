# Transformer-Based Control Learning Research Project

## Overview for AI Agent Researcher

This repository contains a complete research project investigating **transformer-based learning of control policies** for dynamical systems, specifically focusing on the CartPole (inverted pendulum) problem. The research explores how transformer models can learn to imitate optimal control strategies (LQR - Linear Quadratic Regulator) from noisy trajectory data.

**Your Mission**: Analyze this repository to create a comprehensive research poster with sections: Abstract, Introduction, Method, Results, Conclusion, and Discussion. This README provides the roadmap for understanding the project's evolution, challenges, solutions, and outcomes.

## Repository Structure

### 📁 `/information/` - Critical Research Context
This directory contains the **most important information** for understanding the project's development:

- **`meeting_transcripts.txt`** (🔥 **HIGHEST PRIORITY**): Contains detailed meeting transcripts showing:
  - Real-time problem identification and hypothesis formation
  - Evolution of solutions and methodological decisions  
  - Research team discussions about challenges and breakthroughs
  - Performance analysis and interpretation of results
  - **Start here** - these transcripts provide firsthand insight into the research process

- **`recent_updates.md`**: Comprehensive technical summary of the core methodology and findings
- **`LQR_only_model.txt`**: Specific results and observations from LQR-only model experiments

### 📁 `/research_project/` - Implementation and Code
Contains the complete codebase for data generation, model training, and evaluation:

- **Core Training**: `trainSequential_ebonye_cartpole.py`, `test12ebonye_cartpole_noscale.py`
- **Data Generation**: `generate_dataset_cartpole_ebonye.py`
- **Model Architecture**: `models.py` (transformer-based control model)
- **Evaluation**: `eval.py`, `evaluate_checkpoints.py`
- **Environment Setup**: `environment.yml`

## Research Problem Statement

**Core Challenge**: Traditional control methods require explicit mathematical models of system dynamics. This research investigates whether transformer models can learn optimal control policies directly from observational data, specifically addressing the fundamental problem that **you cannot learn LQR gains K from data if the state x → 0** (since u = Kx → 0 when x → 0).

**Key Innovation**: Injection of Gaussian noise during the LQR phase to prevent state collapse, maintaining informative control signals for the model to learn from.

## Methodology Overview

### 1. **Data Generation Strategy**
- Generate trajectories using energy-based swing-up controller + LQR stabilizer
- **Critical Innovation**: Inject Gaussian noise into LQR phase only
- Noise prevents state decay to zero, keeping control signals u = Kx visible
- Filter out failed trajectories (those that don't stabilize)

### 2. **Model Architecture**
- GPT2-based transformer model
- Input features: cos(θ), sin(θ), θ̇, x, ẋ, actions, goal distance
- Context-dependent learning (context lengths 1-50+)
- Output: Control actions for swing-up and stabilization

### 3. **Training Process**
- Train on ~19M trajectory traces
- Filter out ~200-300 failed trajectories per 3000-sample batch
- Model learns to switch between swing-up and LQR modes
- Uses only successful stabilization sequences

### 4. **Evaluation Metrics**
- **L2 trajectory distance** during swing-up (imitation fidelity)
- **LQR cost** for stabilization (energy + control effort)
- **Generalization testing** across different pendulum masses and lengths

## Key Research Findings

### **Breakthrough Discovery**: Context-Dependent Performance
- **Context 1**: Model finds its own stabilization strategy, often outperforming ground truth
- **Context 30+**: Model behavior closely matches ground truth LQR controller
- **Surprising Result**: Sometimes lower context performs better than higher context

### **Noise Injection Success**
- Model learns smooth control despite training on noisy trajectories
- Predictions represent what clean trajectory "would have been"
- Demonstrates generalization beyond training noise

### **Learning LQR Gains Implicitly**
- Model successfully learns K matrix relationships without explicit mathematical formulation
- Shows understanding of system dynamics and control objectives
- Maintains stability even with oscillations around equilibrium

## Research Challenges Encountered

1. **State Collapse Problem**: Initial attempts failed because perfect LQR drives states to zero
2. **Context Length Paradox**: Unexpected performance degradation at higher context lengths
3. **Generalization Questions**: Uncertainty about method applicability beyond CartPole
4. **Baseline Comparisons**: Difficulty in fair comparison with traditional methods (DMD)

## 🚀 Next Steps: Proving Generalization

**Critical Research Direction**: The immediate next phase focuses on demonstrating that this approach is **truly general** and can achieve **in-context learning** with minimal fine-tuning across entirely new dynamical systems:

### **Target Systems for Generalization Testing**
1. **Acrobot (Double Pendulum)**: 
   - More complex underactuated system
   - Tests ability to handle increased dimensionality
   - Validates swing-up strategies for multi-link systems

2. **Mountain Car**: 
   - Continuous control in different domain
   - Tests energy-based reasoning in different context
   - Simpler dynamics but different control paradigm

### **Generalization Hypothesis**
The research aims to prove that the transformer model can:
- **Transfer learned control principles** from CartPole to new systems
- **Adapt with minimal fine-tuning** rather than training from scratch
- **Demonstrate in-context learning** by understanding new dynamics from few examples
- **Maintain the noise injection benefits** across different system types

### **Expected Impact**
Success would demonstrate that this approach represents a **fundamental breakthrough** in control learning, showing that transformers can learn general control principles rather than system-specific behaviors. This would position the work as a major contribution to both control theory and machine learning, with implications for:
- Rapid controller development for new systems
- Transfer learning in control applications  
- Model-free control for complex dynamics
- Unified frameworks for diverse control problems

## Instructions for AI Agent

### Phase 1: Deep Dive Analysis
1. **Start with `meeting_transcripts.txt`** - This is your primary source for understanding:
   - Problem evolution and solution development
   - Team thought processes and decision-making
   - Performance interpretations and insights

2. **Study `recent_updates.md`** for technical methodology details

3. **Examine key code files**:
   - `models.py` - understand transformer architecture
   - `generate_dataset_cartpole_ebonye.py` - data creation process
   - `eval.py` - evaluation methodology
   - Training scripts for implementation details

### Phase 2: Research Poster Creation
Create a poster with these sections:

#### **Abstract** (150-200 words)
- Problem: Learning control from data vs. traditional model-based approaches
- Method: Transformer learning from noisy LQR trajectories
- Key finding: Context-dependent performance and implicit LQR learning
- Significance: Potential for model-free control learning

#### **Introduction** (200-250 words)
- Control theory background (LQR, energy-based control)
- Limitations of traditional approaches
- Promise of data-driven control learning
- Research question and hypothesis

#### **Method** (300-350 words)
- CartPole system description
- Noise injection strategy and rationale
- Transformer architecture details
- Training and evaluation procedures

#### **Results** (250-300 words)
- Context-dependent performance findings
- Comparison with ground truth LQR
- Generalization across system parameters
- Quantitative metrics (trajectory matching, LQR cost)

#### **Conclusion** (150-200 words)
- Key contributions and findings
- Implications for control learning
- **Critical next step**: Proving generalization to Acrobot and Mountain Car
- Vision for universal control learning framework

#### **Discussion** (200-250 words)
- Interpretation of context length effects
- Noise injection as training strategy
- Limitations and challenges
- **Future work**: Generalization to Acrobot and Mountain Car systems
- Broader impact on control theory and in-context learning

### Phase 3: Technical Details to Include
- Mathematical formulations from `recent_updates.md`
- Specific performance numbers from meeting transcripts
- Architecture details from code analysis
- Experimental setup and parameters

## Additional Resources

- **Environment Setup**: Use `environment.yml` for reproducing the computational environment
- **Configuration Files**: Check `/conf/` directory for experimental parameters
- **Jupyter Notebook**: `plotting_jupyter_cartpole.ipynb` may contain visualization code

## Key Equations to Reference

1. **Control Law**
2. **Dynamics**+1} + ε
3. **LQR Cost**
4. **Energy Error**

## Success Criteria for Your Analysis

✅ Demonstrate understanding of the noise injection innovation
✅ Explain the context-dependent performance phenomenon  
✅ Connect code implementation to theoretical concepts
✅ Identify key research contributions and limitations
✅ Create a compelling narrative of problem → solution → results

**Remember**: This research represents a novel approach to learning control policies. Focus on the innovation of using noise to maintain training signal informativeness and the surprising context-dependent learning behaviors observed.

Good luck with your analysis and poster creation!