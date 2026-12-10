# econ3916-lab23-fedspeak
# Reading the Fed: FOMC Minutes as Data

## Objective

I turned 243 sets of FOMC meeting minutes into data to see what word counts and TF-IDF can and can't tell us about what the Fed was saying.

## Methodology

- Loaded the minutes of 243 FOMC meetings, from 2000-02-02 to 2026-07-29.
- Cleaned the text: lowercase, letters only, stop words and one- or two-letter words removed, and words reduced to their dictionary form with WordNet's lemmatizer.
- Built a TF-IDF matrix of 243 documents by 5,000 terms with scikit-learn's `TfidfVectorizer`, keeping terms used in at least 5 meetings and in no more than 85% of them.
- Scored each meeting's net sentiment, (positive − negative) / total tokens, and uncertainty, uncertainty words / total tokens, with short word lists in the style of Loughran-McDonald.
- Plotted both scores over time with a 12-month rolling average, against four events: Lehman (Sept 2008), the taper remarks (May 2013), the COVID emergency meeting (March 2020) and the first rate rise of 2022.
- Wrote my own function, `tfidf_score()`, that computes the textbook TF-IDF score of a word in a document.

## Key Findings

- **Top TF-IDF terms:** the top terms by average TF-IDF were messrs, july, loan, january, october, september, august, march, june and april. Eight of the ten are month names, so the strongest signal in the matrix is partly when a meeting happened, not what was said.
- **Sentiment:** mean net sentiment was 0.0070, and the most negative meeting was 16 December 2008 (−0.0192), the meeting that cut rates to near zero.
- **Events:** net sentiment dropped below zero in the 2008–2009 crisis, but uncertainty didn't spike at the taper or COVID (it fell to 0.0181 in 2020), and sentiment stayed positive during the 2022 tightening, because the word lists read words like "growth" and "strong" as good news whatever the policy stance.
- **My function:** `tfidf_score()` gave 0.01852 for "coronavirus" in the 15 March 2020 minutes and 0.01205 for "tariff" in May 2025, words the fixed word lists could never flag. "Inflation" scored 0 everywhere, since every meeting uses it.
