!pip install nltk -q

# STEP 1: Import libraries
import re
import nltk
import string

from nltk.tokenize import wordpunct_tokenize
from nltk.corpus import stopwords

# STEP 2: Download NLTK resources
nltk.download('stopwords')

# STEP 3: Input Kannada and English text
text = """
ನಮಸ್ಕಾರ!!! ನನ್ನ ಹೆಸರು ಶಿರಿನ್ ತಬಸ್ಸುಮ್.
ನಾನು Python Programming ಕಲಿಯುತ್ತಿದ್ದೇನೆ @2026.
ಕಂಪ್ಯೂಟರ್ ವಿಜ್ಞಾನವು ತುಂಬಾ ಪ್ರಮುಖ ಆಗಿದೆ!!!
ಇದು ದತ್ತಾಂಶ ಶುದ್ಧೀಕರಣ ದತ್ತಾಂಶ ಪೂರ್ವಸಂಸ್ಕರಣೆ ಉದಾಹರಣೆಯಾಗಿದೆ.
ನಾವು ಕೃತಕ ಬುದ್ಧಿಮತ್ತೆ ಮತ್ತು Deep Learning ಕಲಿಯಬೇಕು #123.
"""

print("========== ORIGINAL TEXT ==========")
print(text)

# STEP 4: Convert English letters to lowercase
lower_text = text.lower()

print("\n========== LOWERCASE TEXT ==========")
print(lower_text)

# STEP 5: Remove punctuation
no_punctuation = lower_text.translate(
    str.maketrans('', '', string.punctuation)
)

print("\n========== PUNCTUATION REMOVAL ==========")
print(no_punctuation)

# STEP 6: Remove special characters and numbers
clean_text = re.sub(
    r'[^a-zA-Z\u0C80-\u0CFF\s]',
    '',
    no_punctuation
)

print("\n========== SPECIAL CHARACTER REMOVAL ==========")
print(clean_text)

# STEP 7: Remove extra spaces
clean_text = re.sub(r'\s+', ' ', clean_text).strip()

print("\n========== SPACE CLEANING ==========")
print(clean_text)

# STEP 8: Tokenization
tokens = wordpunct_tokenize(clean_text)

print("\n========== TOKENIZATION ==========")
print(tokens)

# STEP 9: Kannada and English stopword removal
kannada_stopwords = {
    'ಮತ್ತು', 'ಇದು', 'ಅದು', 'ನಾನು',
    'ನಾವು', 'ನನ್ನ', 'ನೀವು', 'ಆಗಿದೆ',
    'ಇದೆ', 'ಇಲ್ಲಿ', 'ಅಲ್ಲಿ', 'ತುಂಬಾ'
}

english_stopwords = set(stopwords.words('english'))

filtered_words = [
    word for word in tokens
    if word.lower() not in english_stopwords
    and word not in kannada_stopwords
]

print("\n========== STOPWORD REMOVAL ==========")
print(filtered_words)

# STEP 10: Final cleaned text
final_text = ' '.join(filtered_words)

print("\n========== FINAL CLEANED TEXT ==========")
print(final_text)

# STEP 11: Comparison
print("\n========== BEFORE AND AFTER ==========")
print("Original Text:", text)
print("Cleaned Text :", final_text)

print("\nKannada and English Text Preprocessing Completed!")
