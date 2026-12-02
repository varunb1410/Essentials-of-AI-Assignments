# Food and Wine Ontology

## Overview

An AI-based recommendation system that identifies suitable wines for different food items using ontology, fuzzy logic and Bayesian reasoning.

## Features

- W3C Wine Ontology integration
- Wine attribute extraction and ontology reasoning
- Food knowledge base
- Knowledge graph visualization
- Exact and fuzzy matching
- Bayesian reasoning
- Hybrid recommendation system
- Functional testing and score comparison

## Technologies Used

- Python
- Jupyter Notebook
- RDFLib
- NumPy
- Pandas
- NetworkX
- Matplotlib

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open `Wine_Ontology.ipynb` and execute the cells sequentially.

## Results

The system generates ranked recommendations for ten food items. All functional test cases passed successfully.

## Limitations

The compatibility rules and probability model are manually defined. Recommendations are not validated against real-world pairing data.

## Knowledge Source

W3C Wine Ontology:
https://www.w3.org/TR/owl-guide/wine.rdf