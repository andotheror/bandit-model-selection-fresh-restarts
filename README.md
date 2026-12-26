# Optimal Model Selection from Expected Bandit Regret Alone

Can a learner choose among stochastic bandit algorithms when only one has a guaranteed expected regret bound?

For stochastic bandit model selection with fresh restarts, we characterize minimax regret without assuming a tail bound for that algorithm or any regret guarantee for its competitors. For K base algorithms with one guaranteed expected regret bound A√n after n pulls, minimax expected regret over T rounds is Θ(min{T, A√(KT)}). For more general regret exponents, we also quantify the tradeoff between expected regret and performance across all confidence levels for a single policy. The method stops a run when its observed reward deficit crosses a threshold. An application to noisy optimization of smooth functions gives sharp cumulative regret bounds for Matérn kernel balls.

Keywords: bandit model selection, stochastic bandits, restarts, confidence bounds

[Paper](main.pdf) | [Publication page](https://andotheror.github.io/p/optimal-model-selection-from-expected-bandit-regret-alone.html) | [DOI](https://doi.org/10.5281/zenodo.25620322)
