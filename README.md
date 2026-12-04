[README.md](https://github.com/user-attachments/files/35872056/README.md)
# NLP Text Cleaning with Regex 🧹

A beginner-friendly notebook on **text cleaning for Natural Language Processing (NLP)** using Python's `re` (regular expressions) module.

Raw text, such as reviews, tweets, and scraped web pages, is usually messy. It contains HTML tags, URLs, numbers, punctuation, and extra whitespace. This notebook introduces the most common regex patterns used to clean that text before tokenization, vectorization, or modeling.

## Common Regex Patterns Covered

| Pattern | Meaning | Examples |
|---|---|---|
| `\d+` | One or more digits | `2026`, `123`, `98765` |
| `\s+` | One or more whitespace characters (spaces, tabs, newlines) | extra spaces, tabs, line breaks |
| `https?://\S+` | Simple URL pattern (`http://` or `https://`) | `https://example.com`, `http://google.com` |
| `<.*?>` | Basic HTML tag (non-greedy, up to the nearest `>`) | `<p>`, `</p>`, `<h1>` |
| `[^a-zA-Z\s]` | Any character that is not an English letter or whitespace | `123`, `!`, `@`, `#` |

> **Note:** `[^a-zA-Z\s]` matches a single character at a time. Use `[^a-zA-Z\s]+` to match runs of consecutive non-letter characters.

## Sample Text

The notebook works on a deliberately messy sample string containing HTML tags, a URL, numbers, punctuation, and mixed casing:

```text
<p> WOW!!! I bought 2 phones in 2026.
Visit https://shop.com for more info.
This product is AMAZING!!! </p>
```

## Requirements

- Python 3.x
- No external libraries needed (uses the built-in `re` module)

## How to Run

1. Open `NLP_Text_cleaning.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or [Google Colab](https://colab.research.google.com/).
2. Run the cells from top to bottom.

## Typical Text Cleaning Pipeline

1. Remove HTML tags
2. Remove URLs
3. Remove numbers and special characters
4. Convert to lowercase
5. Normalize extra whitespace

## Project Structure

```
.
├── NLP_Text_cleaning.ipynb   # Regex text cleaning notebook
└── README.md                 # This file
```

## Next Steps

- Tokenization
- Stopword removal
- Stemming and lemmatization
- Feature extraction (Bag of Words, TF-IDF)
- Text classification and sentiment analysis
