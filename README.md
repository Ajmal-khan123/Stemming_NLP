Text Stemming Techniques with NLTK

A Python Jupyter Notebook demonstrating fundamental Natural Language Processing (NLP) stemming algorithms using the Natural Language Toolkit (NLTK). This project compares how different stemmers reduce inflected words to their base or root forms across various sample datasets.

Overview

Stemming is a core text-preprocessing technique in NLP used to normalize words by stripping prefixes and suffixes. This notebook explores four distinct stemming implementations provided by nltk.stem:
1. Porter Stemmer (PorterStemmer) – Applies a classic, rule-based suffix-stripping algorithm for English text.
2. Snowball Stemmer (SnowballStemmer) – An improved, more consistent successor to the Porter Stemmer (also known as Porter2) supporting multiple languages.
3. Lancaster Stemmer (LancasterStemmer) – An aggressive, iterative stemming algorithm that often produces shorter root stems.
4. Regexp Stemmer (RegexpStemmer) – A customizable stemmer that removes suffixes matching user-defined regular expression patterns (e.g., ing$, ed$, ly$).

Project Structure

text
├── Stemming_eU1crL.ipynb   # Jupyter Notebook containing stemming examples and outputs
└── README.md               # Project documentation
Use code with caution.

Prerequisites

• Python 3.8+ (tested on Python 3.14)
• NLTK (nltk)
• Jupyter Notebook or JupyterLab

Installation & Setup

1. Clone the repository:bash
git clone <your-repository-url>
cd <your-repository-folder>
Use code with caution.
2. Create and activate a virtual environment (optional):bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
Use code with caution.
3. Install dependencies:bash
pip install nltk notebook
Use code with caution.

Usage

1. Launch Jupyter Notebook:bash
jupyter notebook
Use code with caution.
2. Open Stemming_eU1crL.ipynb.
3. Run the cells sequentially to inspect the original word lists and compare the stemmed outputs across Porter, Snowball, Lancaster, and Regexp stemmers.

Example Output Comparison


Input Word	Porter Stemmer	Snowball Stemmer	Lancaster Stemmer	Regexp (ed$)
running
	run	run	run	running
happily
	happili	happili	happy	happily
Analyzeing
	analyz	analyz	analys	Analyzeing
Applying
	appli	appli	apply	Applying
Called
	call	call	cal	Call


Notes & Observations

• Over-stemming vs. Under-stemming: The Lancaster Stemmer is noticeably more aggressive (e.g., Analyzeing → analys), whereas Porter and Snowball preserve slightly longer roots (analyz).
• Proper Nouns: Standard stemmers automatically lowercase input tokens and attempt to strip suffixes even from proper names.
• Custom Regex Rules: In RegexpStemmer, combining multiple suffix rules requires regex alternation (e.g., r"(ed|ly)$"), as Python's or operator evaluates to the first non-empty string (r'ed$').

License

This project is open-source and available under the MIT License.
