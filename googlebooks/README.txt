Google Books word frequency list (top 500,000 English words, lowercase)
======================================================================

top_english_words_lower_500000.txt is the complete, unchanged file from
david47k's "top-english-wordlists":
  https://github.com/david47k/top-english-wordlists
  (file: https://raw.githubusercontent.com/david47k/top-english-wordlists/master/top_english_words_lower_500000.txt)
  downloaded 2026-12-02, 4,375,678 bytes, md5 57c92f654f184ae57036fb8d16825f4e.
One word per line, most used first.

Data source (from that project's README): Google Books Ngram English data set,
version 20120701, years 1950 to 2012.

License (from that project's README): "This compilation is licensed under a
Creative Commons Attribution 3.0 Unported License."
  https://creativecommons.org/licenses/by/3.0/

How Gobblegle uses it
  The game dictionary in_all_three_books333k.txt holds every word that is in
  all three of these lists:
    2of12inf
    NWL2023
    the first 333,333 lines of this file ("Google Books top 333k")
  consolidated_wordlist_books333k.csv shows, for every word, which of the three
  lists have it (1 = has it, 0 = doesn't). Its 2of12inf and NWL2023 columns are
  copied unchanged from consolidated_wordlist_333k.csv.

  Before 2026-12-02 the game used Google's web top 333k list (Peter Norvig's
  count_1w.txt) instead. That dictionary is in_all_three_333k.txt, with
  consolidated_wordlist_333k.csv; both are kept but no longer used.

  The switch, counting words of 4+ letters (the only ones the game uses):
    57,861 words before, 65,662 after
    8,510 words added (e.g. WINDIER, TIBIAS)
    709 words dropped (e.g. ACHOO, TAKEOUTS), because they are not in the
    Google Books top 333k
