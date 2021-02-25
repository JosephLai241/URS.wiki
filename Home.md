![GitHub contributors](https://img.shields.io/github/contributors/JosephLai241/URS)
![GitHub closed issues](https://img.shields.io/github/issues-closed-raw/JosephLai241/URS)
![License](https://img.shields.io/github/license/JosephLai241/URS)
![Lines of code](https://img.shields.io/tokei/lines/github/JosephLai241/URS)

Welcome to **URS** - a comprehensive Reddit scraping command-line tool written in Python.

This wiki merely serves as a repository statistics page and an archive for all iterations of URS. This exists for me to see the evolution of my programming/skills and for anyone who is also curious how this repository has evolved since its inception.

# Repository Statistics

I found this dope statistics tool called [Star Chart](https://starchart.cc/) and wanted to display it somewhere in this repository. It plots the repository's stars over time, which is such a cool feature and definitely something I am very interested in seeing.

[![URS stargazers over time](https://starchart.cc/JosephLai241/URS.svg)](https://starchart.cc/JosephLai241/URS)

I will also display the hit count. Maybe one day this repository will blow up again because of Reddit events such as the r/wallstreetbets fiasco that occurred in late January 2021.

[![URS hitcount](http://hits.dwyl.io/JosephLai241/URS.svg)](http://hits.dwyl.io/JosephLai241/URS)

I would love to see these statistics if something like that happens again, so consider the media above as future-proofing this wiki.

# Major Iterations

| &nbsp; | **v1.0.0** | **v2.0.0** | **v3.0.0** |
| ------ | ---------- | ---------- | ----------- |
**CLI?** | No | Yes | Yes |
**What Does It Scrape?** | Subreddits Only | Subreddits Only | Subreddits, Redditors, Post Comments |
**Export Options** | CSV | CSV | CSV, JSON |
**READMEs** | [README](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/30e3f785810bb2d252b0e7c5ecb382dca224a9c5/README.md) | [README](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/2b29dffb2593c171876f7fe7f3aec3dd7d4d9e76/README.md) | [README](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/498b8245187624e615745648e364d6061437ea61/README.md) |
**Scraper** | [reddit_scraper.py](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/30e3f785810bb2d252b0e7c5ecb382dca224a9c5/reddit_scraper.py) | [scraper.py](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/2b29dffb2593c171876f7fe7f3aec3dd7d4d9e76/scraper.py) | [scraper.py](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/498b8245187624e615745648e364d6061437ea61/scraper.py) |
**Requirements Text File** | N/A | [requirements.txt](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/2b29dffb2593c171876f7fe7f3aec3dd7d4d9e76/requirements.txt) | [requirements.txt](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/498b8245187624e615745648e364d6061437ea61/requirements.txt) |

# v3.0.0+ Iterations

| &nbsp; | **New Features** | 
| ------ | ---------------- |
| **v3.1.0** | <ul> <li>***Major*** code refactor. **Applied OOP concepts** to existing code and rewrote methods in attempt to **improve readability, maintenance, and scalability**.</li> <li>**New in 3.1.0**:</li> <ul> <li>**Scrapes will now be exported to the `scrapes/` directory** within a subdirectory corresponding to the date of the scrape. These directories are automatically created for you when you run URS.</li> <li>Added **log decorators** that record what is happening during each scrape, which scrapes were ran, and any errors that might arise during runtime in the log file `scrapes.log`. The log is stored in the same subdirectory corresponding to the date of the scrape.</li> <li>**Replaced bulky titles with minimalist titles** for a cleaner look.</li> <li>**Added color to terminal output**.</li> </ul> <li>**Improved naming convention** for scripts.</li> <li>Integrating **Travis CI** and **Codecov**.</li> <li>Updated community documents located in the `.github/` directory: `BUG_REPORT`, `CONTRIBUTING`, `FEATURE_REQUEST`, `PULL_REQUEST_TEMPLATE`, and `STYLE_GUIDE`</li> <li>Numerous changes to Readme. The most significant change was **splitting and storing walkthroughs in `docs/`**.</li> </ul> |
| **v3.1.1** | <ul> <li>**Added time filters for Subreddit categories (Controversial, Search, Top)**.</li> <li>**Updated README to reflect new changes**.</li> <li>**Updated style guide**. Made **minor formatting changes to scripts** to reflect new rules.</li> <li>Performed **DRY code review**.</li> </ul> | 