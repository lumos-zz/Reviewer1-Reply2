# Table 1. Model Performance Averaged over Five Random Seeds

| Backbone | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | ALL AUROC | ALL FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| Cifar10 | 90.14 &plusmn; 0.60 | 40.88 &plusmn; 2.49 | 92.94 &plusmn; 0.57 | 27.22 &plusmn; 1.97 | 92.01 &plusmn; 0.60 | 31.77 &plusmn; 2.10 |
| Cifar100 | 77.38 &plusmn; 0.23 | 55.44 &plusmn; 0.45 | 84.51 &plusmn; 0.53 | 47.95 &plusmn; 1.42 | 82.14 &plusmn; 0.35 | 50.44 &plusmn; 0.88 |
| ImageNet200 | 83.33 &plusmn; 0.03 | 55.71 &plusmn; 0.09 | 94.97 &plusmn; 0.03 | 20.96 &plusmn; 0.00 | 90.31 &plusmn; 0.01 | 34.86 &plusmn; 0.02 |
| ImageNet1k | 80.06 &plusmn; 0.27 | 64.10 &plusmn; 0.50 | 96.67 &plusmn; 0.05 | 77.30 &plusmn; 0.22 | 90.02 &plusmn; 0.13 | 34.28 &plusmn; 0.31 |

# Table 2.1. Performance of KPCA and KHE on ImageNet-200

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | ALL AUROC | ALL FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| PCA | 65.79 &plusmn; 0.50 | 76.73 &plusmn; 0.11 | 74.89 &plusmn; 0.30 | 60.78 &plusmn; 0.29 | 71.25 &plusmn; 0.17 | 67.16 &plusmn; 0.22 |
| KPCA | **81.43 &plusmn; 0.17** | **58.91 &plusmn; 0.57** | **92.44 &plusmn; 0.17** | **31.44 &plusmn; 1.49** | **88.04 &plusmn; 0.14** | **42.43 &plusmn; 1.00** |
| HE | 79.72 &plusmn; 0.38 | 67.5 &plusmn; 1.11 | 87.85 &plusmn; 0.77 | 48.48 &plusmn; 1.92 | 84.60 &plusmn; 0.60 | 56.09 &plusmn; 1.40 |
| KHE | **81.70 &plusmn; 0.18** | **61.03 &plusmn; 0.74** | **93.42 &plusmn; 0.18** | **25.76 &plusmn; 0.79** | **88.72 &plusmn; 0.17** | **39.86 &plusmn; 0.71** |

# Table 2.2. Performance of KPCA and KHE on ImageNet-1K

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | ALL AUROC | ALL FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| PCA | 62.12 | 81.03 | 74.53 | 67.59 | 69.57 | 72.97 |
| KPCA | **75.53** | **67.73** | **92.67** | **32.06** | **85.82** | **46.33** |
| HE | **73.31** | 73.92 | 87.63 | 55.57 | 81.90 | 62.91 |
| KHE | 70.76 | **71.9** | **92.10** | **33.53** | **83.56** | **48.88** |

# Table 2.3. Performance of KPCA and KHE on CIFAR-10

| Method | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | ALL AUROC | ALL FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| PCA | 88.62 &plusmn; 0.96 | 41.97 &plusmn; 1.34 | 90.62 &plusmn; 0.64 | 31.63 &plusmn; 0.32 | 89.96 &plusmn; 0.75 | 35.07 &plusmn; 0.58 |
| KPCA | **89.78 &plusmn; 0.31** | **38.37 &plusmn; 1.06** | **91.91 &plusmn; 0.13** | **27.85 &plusmn; 0.53** | **91.20 &plusmn; 0.06** | **31.36 &plusmn; 0.63** |
| HE | 77.87 &plusmn; 1.64 | 83.80 &plusmn; 3.11 | 81.57 &plusmn; 2.67 | 74.05 &plusmn; 6.38 | 80.33 &plusmn; 1.89 | 77.30 &plusmn; 3.31 |
| KHE | **89.56 &plusmn; 0.23** | **37.51 &plusmn; 0.21** | **91.81 &plusmn; 0.08** | **27.73 &plusmn; 0.21** | **91.06 &plusmn; 0.05** | **30.99 &plusmn; 0.04** |

# Table 3. Comparison Results on the CIFAR-10 Dataset

| Backbone | Near-OOD AUROC | Near-OOD FPR95 | Far-OOD AUROC | Far-OOD FPR95 | ALL AUROC | ALL FPR95 |
| --- | --- | --- | --- | --- | --- | --- |
| OpenMax | 87.62 &plusmn; 0.29 | 43.62 &plusmn; 2.27 | 89.62 &plusmn; 0.19 | 29.69 &plusmn; 1.21 | 88.95 &plusmn; 0.41 | 34.33 &plusmn; 3.11 |
| ODIN | 82.87 &plusmn; 1.85 | 76.19 &plusmn; 6.08 | 87.96 &plusmn; 0.61 | 57.62 &plusmn; 4.24 | 86.26 &plusmn; 1.73 | 63.81 &plusmn; 8.14 |
| MDS | 84.20 &plusmn; 2.40 | 49.90 &plusmn; 3.98 | 89.72 &plusmn; 1.36 | 32.22 &plusmn; 3.40 | 87.88 &plusmn; 2.05 | 38.11 &plusmn; 3.86 |
| MDSEns | 60.43 &plusmn; 0.26 | 92.26 &plusmn; 0.20 | 73.90 &plusmn; 0.27 | 61.47 &plusmn; 0.48 | 69.41 &plusmn; 0.40 | 71.73 &plusmn; 0.53 |
| RMDS | 89.80 &plusmn; 0.28 | 38.89 &plusmn; 2.39 | 92.20 &plusmn; 0.21 | 25.35 &plusmn; 0.73 | 91.40 &plusmn; 0.40 | 29.86 &plusmn; 1.92 |
| Gram | 58.66 &plusmn; 4.83 | 90.87 &plusmn; 1.91 | 71.73 &plusmn; 3.20 | 72.34 &plusmn; 6.73 | 67.37 &plusmn; 5.04 | 78.51 &plusmn; 8.16 |
| EBO | 87.58 &plusmn; 0.46 | 61.34 &plusmn; 4.63 | 91.21 &plusmn; 0.92 | 41.69 &plusmn; 5.32 | 90.00 &plusmn; 1.22 | 48.24 &plusmn; 7.39 |
| ReAct | 87.11 &plusmn; 0.61 | 63.56 &plusmn; 7.33 | 90.42 &plusmn; 1.41 | 44.90 &plusmn; 8.37 | 89.31 &plusmn; 1.96 | 51.12 &plusmn; 11.75 |
| VIM | 88.68 &plusmn; 0.28 | 44.84 &plusmn; 2.31 | 93.48 &plusmn; 0.24 | 25.05 &plusmn; 0.52 | 91.88 &plusmn; 0.37 | 31.65 &plusmn; 1.94 |
| KNN | 90.64 &plusmn; 0.20 | 34.01 &plusmn; 0.38 | 92.96 &plusmn; 0.14 | 24.27 &plusmn; 0.40 | 92.19 &plusmn; 0.27 | 27.52 &plusmn; 0.88 |
| ASH | 75.27 &plusmn; 1.04 | 86.78 &plusmn; 1.82 | 78.49 &plusmn; 2.58 | 79.03 &plusmn; 4.22 | 77.42 &plusmn; 3.76 | 81.61 &plusmn; 6.00 |
| SHE | 81.54 &plusmn; 0.51 | 79.65 &plusmn; 3.47 | 85.32 &plusmn; 1.43 | 66.48 &plusmn; 5.98 | 84.06 &plusmn; 2.16 | 70.87 &plusmn; 9.31 |
| GEN | 88.20 &plusmn; 0.30 | 53.67 &plusmn; 3.14 | 91.35 &plusmn; 0.69 | 34.73 &plusmn; 1.58 | 90.30 &plusmn; 1.02 | 41.04 &plusmn; 4.87 |
| FDBD (2024) | 90.58 &plusmn; 0.17 | 35.31 &plusmn; 1.81 | 93.16 &plusmn; 0.44 | 23.91 &plusmn; 1.22 | 92.30 &plusmn; 0.26 | 27.71 &plusmn; 1.17 |
| SCALE (2024) | 82.56 &plusmn; 0.44 | 80.45 &plusmn; 4.93 | 86.39 &plusmn; 2.28 | 67.53 &plusmn; 9.20 | 85.11 &plusmn; 1.56 | 71.83 &plusmn; 6.81 |
| NAC (2024) | 90.93 &plusmn; 0.23 | **30.85 &plusmn; 0.19** | 94.60 &plusmn; 0.50 | **18.31 &plusmn; 0.93** | 93.37 &plusmn; 0.64 | **22.49 &plusmn; 1.27** |
| NCI (2025) | 88.75 &plusmn; 0.28 | 46.81 &plusmn; 1.16 | 91.30 &plusmn; 0.35 | 30.81 &plusmn; 1.03 | 90.45 &plusmn; 0.15 | 36.15 &plusmn; 0.34 |
| KAN (2025) | **90.99 &plusmn; 0.50** | 37.49 &plusmn; 2.36 | **95.69 &plusmn; 0.22** | 19.89 &plusmn; 1.19 | **94.12 &plusmn; 0.59** | 25.75 &plusmn; 2.35 |
| Cifar10 | 90.14 &plusmn; 0.14 | 40.88 &plusmn; 3.28 | 92.94 &plusmn; 0.62 | 27.22 &plusmn; 2.59 | 92.01 &plusmn; 0.45 | 31.77 &plusmn; 2.81 |
