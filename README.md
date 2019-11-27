# Bhutan law: Supreme Court and High Court judgments

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Bhutan's case law, which global-law reads at `bhutan/national/caselaw/`.

Judgments the Judiciary of Bhutan published on its website (judiciary.gov.bt: Supreme Court and High Court judgments, landmark and constitutional cases, from the 2008 High Court lists to the current judgments archive), with the text of each published PDF (its text layer; scans read by local OCR, marked `text_source` in the file). English and Dzongkha versions are separate files. One file and one commit per judgment, in date order, dated the day of the judgment where its text gives it (otherwise 1 January of the year the Judiciary listed it; `date_basis` in each file says which). Protected cases (minors, family and matrimonial, sexual offences, health, asylum) are left out.

Layout: `<court>/<year>/<number>.md` with YAML front matter (court, date, number, url, source).

Currently: 11 judgments (1.6% of the 701 judgment documents in the Judiciary's published lists); 33 held back (2 family, 31 personal identifiers). 657 listed documents have no surviving copy: the Judiciary's sites do not answer from here and neither the Internet Archive nor Common Crawl holds a whole copy (most are the 2008-2010 High Court lists and the 2020-2022 High Court judgments list).
