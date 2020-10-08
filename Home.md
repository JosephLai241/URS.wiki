Welcome to the **Universal Reddit Scraper**, the Reddit scraper that can scrape Subreddits, Redditor profiles, and post comments.

This wiki merely serves as an archive for all iterations of URS. This exists for me to see the evolution of my programming/skills and for anyone who is also curious how this repository has evolved since its inception.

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
