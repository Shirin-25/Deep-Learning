# Install NLTK
!pip install nltk -q

# Import Porter Stemmer
import nltk
from nltk.stem import PorterStemmer

# Create Porter Stemmer object
ps = PorterStemmer()

# Input words
words = [
    "playing",
    "played",
    "plays",
    "running",
    "runner",
    "studies",
    "studying",
    "connected",
    "connection",
    "happiness"
]

# Apply stemming
print("Original Word\tStemmed Word")
print("--------------------------------")

for word in words:
    stem = ps.stem(word)
    print(word, "\t\t", stem)
