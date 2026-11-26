# Curated Free Datasets Directory for Final-Year AI/ML Projects

> **ProjMitra Academic Resources** | [Official Website](https://projmitra.in) | [Dataset Selection Guide](../guides/dataset-selection-guide.md) | [100 Project Ideas](../README.md#master-project-index)

---

## 1. Overview

Finding high-quality, verified, publicly accessible datasets is the most common hurdle in final-year engineering capstone projects. This curated directory lists battle-tested, open-access datasets across all 8 project categories.

---

## 2. Datasets by Domain

### A. Computer Vision & Image Processing
| Dataset Name | Domain / Task | Classes / Volume | License | Access URL |
| :--- | :--- | :--- | :--- | :--- |
| **PlantVillage** | Plant & Crop Leaf Disease Detection | 54,306 images across 38 classes | CC0 Public Domain | [Kaggle PlantVillage](https://www.kaggle.com/datasets/emmarex/plantdisease) |
| **COCO (Common Objects in Context)** | Object Detection, Segmentation | 330,000 images, 80 object classes | CC-BY 4.0 | [cocodataset.org](https://cocodataset.org) |
| **FER-2013** | Facial Emotion Recognition | 35,887 grayscale 48x48 images (7 emotions) | Open Academic | [Kaggle FER2013](https://www.kaggle.com/datasets/msambare/fer2013) |
| **Chest X-Ray Images (Pneumonia)** | Medical Image Classification | 5,863 pediatric chest X-rays | CC-BY 4.0 | [Kaggle Chest X-Ray](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) |
| **Open Images V7** | Object Detection, Tracking, Segmentation | 9 million images with bounding boxes | CC-BY 2.0 | [storage.googleapis.com/openimages](https://storage.googleapis.com/openimages/web/index.html) |
| **Indian Driving Dataset (IDD)** | Autonomous Navigation in Unstructured Traffic | 10,000 driving video frames | Academic Research | [idd.insaan.iiit.ac.in](https://idd.insaan.iiit.ac.in) |

### B. Natural Language Processing & Text
| Dataset Name | Domain / Task | Volume | License | Access URL |
| :--- | :--- | :--- | :--- | :--- |
| **SMS Spam Collection** | SMS Spam Filtering | 5,574 mobile SMS messages | CC0 Public Domain | [UCI SMS Spam](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) |
| **IMDb Movie Reviews** | Binary Sentiment Classification | 50,000 highly polarized movie reviews | Open Research | [ai.stanford.edu/~amaas/data/sentiment](https://ai.stanford.edu/~amaas/data/sentiment/) |
| **CNN / DailyMail** | Multi-sentence Text Summarization | 300,000 unique news articles & summaries | Apache 2.0 | [Hugging Face CNN/DailyMail](https://huggingface.co/datasets/cnn_dailymail) |
| **SQuAD 2.0** | Question Answering / RAG Benchmarking | 150,000 questions on Wikipedia articles | CC-BY-SA 4.0 | [rajpurkar.github.io/SQuAD-explorer](https://rajpurkar.github.io/SQuAD-explorer/) |
| **ISOT Fake News Dataset** | Misinformation & Fake News Classification | 44,898 authentic and flagged news articles | Academic | [UVic ISOT Research Lab](https://www.uvic.ca/ecs/ece/isot/datasets/fake-news/) |
| **Spider Text-to-SQL Benchmark** | Complex Cross-Domain Text-to-SQL | 10,181 questions across 200 databases | CC-BY-SA 4.0 | [yale-lily.github.io/spider](https://yale-lily.github.io/spider) |

### C. Predictive ML, Regression & Analytics
| Dataset Name | Domain / Task | Records / Features | License | Access URL |
| :--- | :--- | :--- | :--- | :--- |
| **Credit Card Fraud Detection** | Imbalanced Binary Fraud Classification | 284,807 transactions (492 frauds) | Open Database (ODbL) | [Kaggle Credit Card Fraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) |
| **Crop Recommendation Dataset** | Precision Agriculture Classification | 2,200 soil & climate records (22 crops) | CC0 Public Domain | [Kaggle Crop Recommendation](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset) |
| **Telco Customer Churn** | Customer Retention & Churn Modeling | 7,043 telecom customers, 21 features | Open Academic | [Kaggle Telco Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |
| **UCI Heart Disease** | Clinical Risk Prediction | 303 patient records, 14 clinical features | CC-BY 4.0 | [UCI Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease) |
| **MovieLens 100K / 1M** | Recommendation Systems (Collaborative Filtering) | 100,000 ratings from 943 users on 1,682 movies | Non-commercial Research | [grouplens.org/datasets/movielens](https://grouplens.org/datasets/movielens/) |
| **Ames Housing Dataset** | Regression (Property Valuation) | 2,930 residential properties, 79 explanatory variables | CC0 | [Kaggle House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) |

### D. Speech, Audio & Multimodal
| Dataset Name | Domain / Task | Classes / Duration | License | Access URL |
| :--- | :--- | :--- | :--- | :--- |
| **RAVDESS Emotional Speech** | Speech Emotion Recognition (SER) | 7,356 speech audio files (8 emotions) | CC-BY 4.0 | [zenodo.org/record/1188976](https://zenodo.org/record/1188976) |
| **UrbanSound8K** | Environmental Audio Event Classification | 8,732 sound excerpts (<=4s), 10 urban classes | CC-BY-NC 3.0 | [urbansounddataset.com](https://urbansounddataset.com/urbansound8k.html) |
| **LibriSpeech ASR** | Automatic Speech Recognition | 1,000 hours of 16kHz read English speech | CC-BY 4.0 | [openslr.org/12](https://www.openslr.org/12/) |

### E. Cybersecurity & Network Intrusion
| Dataset Name | Domain / Task | Records / Attack Types | License | Access URL |
| :--- | :--- | :--- | :--- | :--- |
| **NSL-KDD** | Network Intrusion Detection | 125,973 train records, 4 attack classes | Academic Open | [UNB NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) |
| **CIC-IDS2017** | Modern Network Intrusion Analysis | 2.8 million packet flows, 14 attack profiles | Academic | [UNB CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) |
| **PhishTank Phishing Feed** | Real-time Verified Phishing URLs | 50,000+ active phishing URLs | Open Community | [phishtank.org](https://phishtank.org) |

---

## 3. Best Practices for Dataset Usage

1. **Keep Raw Copies Untouched:** Maintain a `data/raw/` folder that is read-only. Save transformed outputs into `data/processed/`.
2. **Version Your Data:** Document the exact download timestamp and URL in your report.
3. **Cite the Original Authors:** Always include standard academic citations in your final project report references.
