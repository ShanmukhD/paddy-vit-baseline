# \# Paddy Doctor - ViT-Base Baseline

# 

# Fine-tuned google/vit-base-patch16-224 on the Kaggle Paddy Disease Classification dataset (10,407 training images, 10 classes) using a stratified 80/20 split, on-the-fly augmentation, mixed precision (AMP), AdamW, and CosineAnnealingLR.

# 

# \## Setup

# 

# \- Environment: Kaggle GPU with internet access enabled for Hugging Face model download.

# \- Inputs: /kaggle/input/competitions/paddy-disease-classification (train.csv, sample\_submission.csv, train\_images/, test\_images/).

# \- Outputs: /kaggle/working/vit\_paddy\_best.pt, /kaggle/working/metrics.csv, /kaggle/working/submission.csv (3,469 rows).

# \- Run mode: Use Save \& Run All so background training survives idle timeouts; keep weights out of Git (use Releases or Kaggle Output).

# 

# \## Training Trajectory

# 

# | Epoch | Train Loss | Val Accuracy | Val Macro-F1 |

# | :--- | :--- | :--- | :--- |

# | 1 | 0.8914 | 0.8396 | 0.8139 |

# | 2 | 0.3215 | 0.9121 | 0.9027 |

# | 3 | 0.1671 | 0.9390 | 0.9328 |

# | 4 | 0.1110 | 0.9491 | 0.9421 |

# | 5 | 0.0782 | 0.9539 | 0.9503 |

# | 6 | 0.0622 | 0.9587 | 0.9547 |

# 

# \## Validation Results (n = 2,082)

# 

# \- Accuracy: 0.9587

# \- Macro-F1: 0.9547

# \- Weighted F1: 0.9586

# 

# | Class | Precision | Recall | F1 | Support |

# | :--- | :--- | :--- | :--- | :--- |

# | bacterial\_leaf\_blight | 0.9394 | 0.9688 | 0.9538 | 96 |

# | bacterial\_leaf\_streak | 0.9600 | 0.9474 | 0.9536 | 76 |

# | bacterial\_panicle\_blight | 1.0000 | 0.9403 | 0.9692 | 67 |

# | blast | 0.9649 | 0.9483 | 0.9565 | 348 |

# | brown\_spot | 0.9385 | 0.9482 | 0.9433 | 193 |

# | dead\_heart | 0.9965 | 0.9965 | 0.9965 | 288 |

# | downy\_mildew | 0.9040 | 0.9113 | 0.9076 | 124 |

# | hispa | 0.9589 | 0.9498 | 0.9543 | 319 |

# | normal | 0.9537 | 0.9915 | 0.9722 | 353 |

# | tungro | 0.9528 | 0.9266 | 0.9395 | 218 |

# 

# Main error mode: tungro vs. downy\_mildew (9 tungro validation samples predicted as downy\_mildew).

# 

# \## Test Distribution Check (n = 3,469)

# 

# Verified column order, row count, null values, and label set against sample\_submission.csv.

# 

# | Class | Test Count | Test % | Train % |

# | :--- | :--- | :--- | :--- |

# | normal | 609 | 17.6% | 16.9% |

# | blast | 562 | 16.2% | 16.7% |

# | hispa | 542 | 15.6% | 15.3% |

# | dead\_heart | 479 | 13.8% | 13.9% |

# | tungro | 362 | 10.4% | 10.5% |

# | brown\_spot | 316 | 9.1% | 9.3% |

# | downy\_mildew | 206 | 5.9% | 6.0% |

# | bacterial\_leaf\_blight | 159 | 4.6% | 4.6% |

# | bacterial\_leaf\_streak | 125 | 3.6% | 3.7% |

# | bacterial\_panicle\_blight | 109 | 3.1% | 3.2% |

# 

# \## Checkpoint \& Provenance

# 

# \- Checkpoint: vit\_paddy\_best.pt attached to Release v1.0-vit-base.

# \- Source run: Kaggle GPU notebook (Save \& Run All), 6 epochs, validation Macro-F1 0.9547.

- SHA-256: a5c0c28f7bf6c4db2f7c3fd441a1cb5215bc6d0102c7c80251d87fe741c9713c

