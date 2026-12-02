# MLP-vs-GCN-ids

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClarenceBallensky/MLP-vs-GCN-ids/blob/main/MLP_vs_GCN_Intrusion_Detection.ipynb)

## Overview
**Research Question:** Can a Graph Convolutional Network (GCN) improve network intrusion detection by leveraging relationships between network flows, compared with a Multilayer Perceptron (MLP), which treats each flow independently?

Both models classify each network flow as benign or attack, using a 300,001-flow sample of the improved CSE-CIC-IDS2018 dataset (see [Dataset](#dataset)). They share the same features, data splits, loss weighting, and metrics, so the only difference is that the GCN also sees each flow's neighbors in a graph.

**Short Answer:** In this experiment, the GCN matched the MLP but did not clearly outperform it. The MLP was already near a ceiling (test F1 0.9942), which left little room to improve. The GCN's one advantage was catching every port-scan flow the MLP missed, at the cost of a few extra false positives.

## Required Packages / Dependencies
- Python 3
- `torch`
- `torch_geometric`
- `pandas`, `numpy`
- `scikit-learn`
- `matplotlib`
- `pyarrow` (to read the `.parquet` sample)

All of these except `torch_geometric` come preinstalled in Colab; the notebook installs `torch_geometric` itself. To run locally: `pip install torch torch_geometric pandas numpy scikit-learn matplotlib pyarrow`

## How to Run the Code
1. Open the notebook: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClarenceBallensky/MLP-vs-GCN-ids/blob/main/MLP_vs_GCN_Intrusion_Detection.ipynb)
2. Run all cells from the top. The notebook installs `torch_geometric`, downloads the data sample, and verifies its SHA-256 hash.

## Where the Main Code Is Located
- `MLP_vs_GCN_Intrusion_Detection.ipynb`: **the main notebook**, containing the data checks, split, MLP training, graph construction, GCN training, and comparison.
- `Build_Sample.ipynb`: how the data sample was created (optional; not needed to run the project).
- `Results.png`: the comparison figure shown below.

## Results
Test set: 45,001 flows, 6.05% of which are attacks. Precision, recall, and F1 are computed for the attack class.

| Model | Accuracy | Precision | Recall | F1 | False positives | Missed attacks |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| MLP | 0.9993 | 0.9898 | 0.9985 | 0.9942 | 28 | 4 |
| GCN | 0.9993 | 0.9887 | 1.0000 | 0.9943 | 31 | 0 |

![Test metrics and errors for the MLP and GCN](Results.png)

- The models differ by 0.0001 in F1 and by one flow in total errors (32 for the MLP, 31 for the GCN).
- All 4 attacks the MLP missed were `Infiltration - NMAP Portscan` flows, and the GCN caught all of them. This is consistent with a port scan looking like an ordinary short flow on its own but suspicious next to the other probes from the same source IP. It is a hypothesis, not a tested explanation, and it rests on 4 flows from a single run.
- The GCN's extra false positives (31 vs. 28) are benign flows it flagged as attacks, so it traded a little precision for perfect recall.

## Method
- **Task and features:** binary classification (benign vs. attack); all "Attempted" label variants count as attacks. The 82 features are flow statistics, including `Dst Port` and `Protocol`. Identifiers, timestamps, IP addresses, source port, label metadata, and the constant column `Bwd URG Flags` are excluded. IPs are excluded so the models cannot memorize known attackers.
- **Split and scaling:** 70% train / 15% validation / 15% test, stratified on the binary label (seed 42), identical for both models. Features use a signed `log1p` transform, then standardization, with the scaler fit on training rows only.
- **Graph (GCN only):** nodes are the 300,001 flows. Each flow is linked to the next 5 flows in time from the same source IP, plus the reverse links (2,769,142 directed edges). Source IP is used because a few destination IPs are hubs (one DNS server receives ~39% of all flows). 99.96% of edges join flows with the same label.
- **MLP:** 82 → 128 → 64 → 1, ReLU, dropout 0.2. Adam (learning rate 1e-3), mini-batches of 1,024, 30 epochs.
- **GCN:** two `GCNConv` layers (128 and 64 units) followed by a linear output layer, ReLU, dropout 0.2. Adam (learning rate 1e-2), full-batch, 200 epochs. All flows' features take part in message passing, but only training flows' labels enter the loss (transductive setup).
- **Shared:** weighted binary cross-entropy (attacks weighted by the benign-to-attack ratio, about 15.5), and the checkpoint with the best validation F1 is the one evaluated on the test set.

## Limitations
- **Random split:** near-identical attack flows from the same burst appear in both training and test sets, so the scores measure recognizing known attack patterns, not detecting new attack types.
- **The graph partly encodes attacker identity:** each attack type comes from only 1 to 10 source IPs, so grouping flows by source IP also groups them by label. This makes the task easier than real-world traffic.
- **Possible shortcut features:** features such as `Dst Port` may let both models rely on patterns tied to how this dataset's attacks were generated.
- **Different training procedures:** the MLP trained in mini-batches and the GCN trained full-batch, with different learning rates and epoch counts. Neither model was extensively tuned, and the GCN's best validation epoch was 197 of 200, so it may not have fully converged.
- **Scope:** one random seed, one 300,001-flow sample, and binary classification only. Individual attack types, several with 20 or fewer flows, were not evaluated separately.

## Dataset
This project uses the **improved CSE-CIC-IDS2018** dataset from Liu et al. (CNS 2022), which regenerates the flows from the original packet captures with a corrected CICFlowMeter and fixes labeling errors in the original release.

- **Source:** https://intrusion-detection.distrinet-research.be/CNS2022/Datasets/CSECICIDS2018_improved.zip
- **Sample used here:** the full dataset is ~9.8 GB (zipped), so the notebook downloads a pre-built sample (`ids_sample.parquet`, 300,001 rows × 91 columns) from this repo's [v1 release](https://github.com/ClarenceBallensky/MLP-vs-GCN-ids/releases/tag/v1) and checks its SHA-256 hash so everyone trains on identical data.
- **How the sample was made:** rows with missing values were dropped, 10% of each daily CSV was sampled at random, and the combined result was sampled down to ~300k rows (seed 42). [`Build_Sample.ipynb`](Build_Sample.ipynb) is included for reproducibility and transparency; if you rebuild it, the file may differ slightly because of software versions, so treat the v1 release as the official copy.

### Citations
- L. Liu, G. Engelen, T. Lynar, D. Essam, W. Joosen. "Error Prevalence in NIDS datasets: A Case Study on CIC-IDS-2017 and CSE-CIC-IDS-2018." IEEE CNS, 2022. doi:10.1109/CNS56114.2022.9947235
- I. Sharafaldin, A. Habibi Lashkari, A. Ghorbani. "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization." ICISSP, 2018. (original CSE-CIC-IDS2018 / CIC-IDS2017 data)
- T. N. Kipf, M. Welling. "Semi-Supervised Classification with Graph Convolutional Networks." ICLR, 2017. (the GCN layer)
- M. Fey, J. E. Lenssen. "Fast Graph Representation Learning with PyTorch Geometric." ICLR Workshop on Representation Learning on Graphs and Manifolds, 2019. (the library used for `GCNConv`)
