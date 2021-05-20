![GitHub contributors](https://img.shields.io/github/contributors/JosephLai241/URS)
![GitHub closed issues](https://img.shields.io/github/issues-closed-raw/JosephLai241/URS)
![License](https://img.shields.io/github/license/JosephLai241/URS)
![Lines of code](https://img.shields.io/tokei/lines/github/JosephLai241/URS)

Welcome to **URS** - a comprehensive Reddit scraping command-line tool written in Python.

This page merely serves as a place to display repository statistics and an archive for all iterations of URS. This exists for me to see the evolution of my programming/skills and for anyone who is also curious how this repository has evolved since its inception.

# Repository Statistics

I found this dope statistics tool called [Star Chart](https://starchart.cc/) and wanted to display it somewhere in this repository. It plots the repository's stars over time, which is such a cool feature and definitely something I am very interested in seeing.

[![URS stargazers over time](https://starchart.cc/JosephLai241/URS.svg)](https://starchart.cc/JosephLai241/URS)

Additionally, I found another statistics tool called [Spark](https://stars.medv.io/), which displays GitHub stars velocity of this repo for the entire lifetime. 

[![Sparkline](https://stars.medv.io/JosephLai241/URS.svg)](https://stars.medv.io/JosephLai241/URS)

I will also display the hit count. Maybe one day this repository will blow up again because of Reddit events such as the r/wallstreetbets fiasco that occurred in late January 2021.

[![URS hitcount](http://hits.dwyl.io/JosephLai241/URS.svg)](http://hits.dwyl.io/JosephLai241/URS)

I would love to revisit these statistics if something like that happens again, so consider the media above as future-proofing this wiki.

# Major Iterations

This is a table displaying the differences among the major iterations of URS.

| &nbsp; | **v1.0.0** | **v2.0.0** | **v3.0.0** |
| ------ | ---------- | ---------- | ----------- |
**CLI?** | No | Yes | Yes |
**What Does It Scrape?** | Subreddits Only | Subreddits Only | Subreddits, Redditors, submission Comments |
**Export Options** | CSV | CSV | CSV and JSON |
**READMEs** | [README](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/30e3f785810bb2d252b0e7c5ecb382dca224a9c5/README.md) | [README](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/2b29dffb2593c171876f7fe7f3aec3dd7d4d9e76/README.md) | [README](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/498b8245187624e615745648e364d6061437ea61/README.md) |
**Scraper** | [reddit_scraper.py](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/30e3f785810bb2d252b0e7c5ecb382dca224a9c5/reddit_scraper.py) | [scraper.py](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/2b29dffb2593c171876f7fe7f3aec3dd7d4d9e76/scraper.py) | [scraper.py](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/498b8245187624e615745648e364d6061437ea61/scraper.py) |
**Requirements Text File** | N/A | [requirements.txt](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/2b29dffb2593c171876f7fe7f3aec3dd7d4d9e76/requirements.txt) | [requirements.txt](https://github.com/JosephLai241/Universal-Reddit-Scraper/blob/498b8245187624e615745648e364d6061437ea61/requirements.txt) |

# v3.0.0+ Iterations

Here I am listing additional changes that were built on top of v3.0.0. This is basically a modified version of the [Releases](https://github.com/JosephLai241/URS/blob/master/docs/Releases.md) document.

## v3.2.1 - March 28, 2021

## Summary

* **Structured comments export has been upgraded to include comments of all levels.**
    + Structured comments are now the default export format. Exporting to raw format requires including the `--raw` flag.
* ***Tons* of metadata has been added to all scrapers.** See the Full Changelog section for a full list of attributes that have been added.
* **`Credentials.py` has been deprecated in favor of `.env` to avoid hard-coding API credentials.**
* Added more terminal eye candy - Halo has been implemented to spice up the output.

## Full Changelog

### Added

* User interface
    + Added Halo to spice up the output while maintaining minimalism.
* Source code
    + Created a comment `Forest` and accompanying `CommentNode`.
        * The `Forest` contains methods for inserting `CommentNode`s, including a depth-first search algorithm to do so.
    + `Subreddit.py` has been refactored and submission metadata has been added to scrape files:
        * `"author"`
        * `"created_utc"`
        * `"distinguished"`
        * `"edited"`
        * `"id"`
        * `"is_original_content"`
        * `"is_self"`
        * `"link_flair_text"`
        * `"locked"`
        * `"name"`
        * `"num_comments"`
        * `"nsfw"`
        * `"permalink"`
        * `"score"`
        * `"selftext"`
        * `"spoiler"`
        * `"stickied"`
        * `"title"`
        * `"upvote_ratio"`
        * `"url"`
    + `Comments.py` has been refactored and submission comments now include the following metadata:
        * `"author"`
        * `"body"`
        * `"body_html"`
        * `"created_utc"`
        * `"distinguished"`
        * `"edited"`
        * `"id"`
        * `"is_submitter"`
        * `"link_id"`
        * `"parent_id"`
        * `"score"`
        * `"stickied"`        
    + ***Major*** refactor for `Redditor.py` on top of adding additional metadata.
        * Additional Redditor information has been added to scrape files:
            + `"has_verified_email"`
            + `"icon_img"`
            + `"subreddit"`
            + `"trophies"`
        * Additional Redditor comment, submission, and multireddit metadata has been added to scrape files:
            + `subreddit` objects are nested within `comment` and `submission` objects and contain the following metadata:
                * `"can_assign_link_flair"`
                * `"can_assign_user_flair"`
                * `"created_utc"`
                * `"description"`
                * `"description_html"`
                * `"display_name"`
                * `"id"`
                * `"name"`
                * `"nsfw"`
                * `"public_description"`
                * `"spoilers_enabled"`
                * `"subscribers"`
                * `"user_is_banned"`
                * `"user_is_moderator"`
                * `"user_is_subscriber"`
            + `comment` objects will contain the following metadata:
                * `"type"`
                * `"body"`
                * `"body_html"`
                * `"created_utc"`
                * `"distinguished"`
                * `"edited"`
                * `"id"`
                * `"is_submitter"`
                * `"link_id"`
                * `"parent_id"`
                * `"score"`
                * `"stickied"`
                * `"submission"` - contains additional metadata
                * `"subreddit_id"`
            + `submission` objects will contain the following metadata:
                * `"type"`
                * `"author"`
                * `"created_utc"`
                * `"distinguished"`
                * `"edited"`
                * `"id"`
                * `"is_original_content"`
                * `"is_self"`
                * `"link_flair_text"`
                * `"locked"`
                * `"name"`
                * `"num_comments"`
                * `"nsfw"`
                * `"permalink"`
                * `"score"`
                * `"selftext"`
                * `"spoiler"`
                * `"stickied"`
                * `"subreddit"` - contains additional metadata
                * `"title"`
                * `"upvote_ratio"`
                * `"url"`
            + `multireddit` objects will contain the following metadata:
                * `"can_edit"`
                * `"copied_from"`
                * `"created_utc"`
                * `"description_html"`
                * `"description_md"`
                * `"display_name"`
                * `"name"`
                * `"nsfw"`
                * `"subreddits"`
                * `"visibility"`
        * `interactions` are now sorted in alphabetical order.
    + CLI
        * Flags
            + `--raw` - Export comments in raw format instead (structure format is the default)
    + Created a new `.env` file to store API credentials.
* `README`
    + Added new bullet point for The Forest Markdown file.
* Tests
    + Added a new test for the `Status` class in `Global.py`.
* Repository documents
    + Added "The Forest".
        * This Markdown file is just a place where I describe how I implemented the `Forest`.

### Changed

* User interface
    + Submission comments scraping parameters have changed due to the improvements made in this pull request.
        * Structured comments is now the default format.
            + Users will have to include the new `--raw` flag to export to raw format. 
        * Both structured and raw formats can now scrape all comments from a submission.
* Source code
    + The submission comments JSON file's structure has been modified to fit the new `submission_metadata` dictionary. `"data"` is now a dictionary that contains the submission metadata dictionary and scraped comments list. Comments are now stored in the `"comments"` field within `"data"`.
    + Exporting Redditor or submission comments is now forbidden.
        * URS will ignore the `--csv` flag if it is present while trying to use either scraper.
    + The `created_utc` field for each Subreddit rule is now converted to readable time.
    + `requirements.txt` has been updated.
        * **As of v1.20.0, `numpy` has dropped support for Python 3.6, which means Python 3.7+ is required for URS.**
            + `.travis.yml` has been modified to exclude Python 3.6. Added Python 3.9 to test configuration.
            + Note: Older versions of Python can still be used by downgrading to numpy<=1.19.5.
    + Reddit object validation block has been refactored.
        * A new reusable module has been defined at the bottom of `Validation.py`.
    + `Urs.py` no longer pulls API credentials from `Credentials.py` as it is now deprecated.
        * Credentials are now read from the `.env` file.
    + Minor refactoring within `Validation.py` to ensure an extra Halo line is not rendered on failed credential validation.
* `README`
    + Updated the Comments section to reflect new changes to comments scraper UI.
* Repository documents
    + Updated `How to Get PRAW Credentials.md` to reflect new changes.
* Tests
    + Updated CLI usage and examples tests.
    + Updated `c_fname()` test because submission comments scrapes now follow a different naming convention.

### Deprecated

* User interface
    + Specifying `0` comments does not only export all comments to raw format anymore. Defaults to structured format.
* Source code
    + Deprecated many global variables defined in `Global.py`:
        * `eo`
        * `options`
        * `s_t`
        * `analytical_tools`
    + `Credentials.py` has been replaced with the `.env` file.
    + The `LogError.log_login` decorator has been deprecated due to the refactor within `Validation.py`.

## v3.2.0 - February 25, 2021

### **SUMMARY**

* Added analytical tools 
* Significantly improved JSON structure
* Deprecated `--json`
* Added many new flags
* Improved error handling and logging
* Bug fixes
* New method comment style (Numpy/Scipy docstrings)
* Code refactor

---

### Added

* User Interface
    + Analytical tools
        * Word frequencies generator.
        * Wordcloud generator.
* Source code
    + CLI
        * Flags
            + `-e` - Display additional example usage.
            + `--check` - Runs a quick check for PRAW credentials and displays the rate limit table after validation.
            + `--rules` - Include the Subreddit's rules in the scrape data (for JSON only). This data is included in the `subreddit_rules` field.
            + `-f` - Word frequencies generator.
            + `-wc` - Wordcloud generator.
            + `--nosave` - Only display the wordcloud; do not save to file.
        * Added additional verbose feedback if invalid arguments are given.
    + Log decorators
        * Added new decorator to log individual argument errors.
        * Added new decorator to log when no Reddit objects are left to scrape after failing validation check.
        * Added new decorator to log when an invalid file is passed into the analytical tools.
        * Added new decorator to log when the `scrapes` directory is missing, which would cause the new `make_analytics_directory()` method in `DirInit.py` to fail. 
            + This decorator is also defined in the same file to avoid a circular import error.
    + ASCII art
        * Added new art for the word frequencies and wordcloud generators.
        * Added new error art displayed when a problem arises while exporting data.
        * Added new error art displayed when Reddit object validation is completed and there are no objects left to scrape.
        * Added new error art displayed when an invalid file is passed into the analytical tools.
* `README` 
    + Added new Contact section and moved contact badges into it.
        + Apparently it was not obvious enough in previous versions since users did not send emails to the address specifically created for URS-related inquiries.
    + Added new sections for the analytical tools.
    + Updated demo GIFs
        * Moved all GIFs to a separate branch to avoid unnecessary clones.
        * Hosting static images on Imgur.
* Tests
    + Added additional tests for analytical tools.

### Changed

* User interface
    + JSON is now the default export option. `--csv` flag is required to export to CSV instead.
    + Improved JSON structure.
        * PRAW scraping export structure:
            + Scrape details are now included at the top of each exported file in the `scrape_details` field.
                * Subreddit scrapes - Includes `subreddit`, `category`, `n_results_or_keywords`, and `time_filter`.
                * Redditor scrapes - Includes `redditor` and `n_results`.
                * Submission comments scrapes - Includes `submission_title`, `n_results`, and `submission_url`.
            + Scrape data is now stored in the `data` field.
                * Subreddit scrapes - `data` is a list containing submission objects.
                * Redditor scrapes - `data` is an object containing additional nested dictionaries: 
                    + `information` - a dictionary denoting Redditor metadata, 
                    + `interactions` - a dictionary denoting Redditor interactions (submissions and/or comments). Each interaction follows the Subreddit scrapes structure.
                * Submission comments scrapes - `data` is an list containing additional nested dictionaries.
                    + Raw comments contains dictionaries of `comment_id: SUBMISSION_METADATA`.
                    + Structured comments follows the structure seen in raw comments, but includes an extra `replies` field in the submission metadata, holding a list of additional nested dictionaries of `comment_id: SUBMISSION_METADATA`. This pattern repeats down to third level replies.
        * Word frequencies export structure:
            + The original scrape data filepath is included in the `raw_file` field.
            + `data` is a dictionary containing `word: frequency`.
    + Log:
        * `scrapes.log` is now named `urs.log`.
        * Validation of Reddit objects is now included - invalid Reddit objects will be logged as a warning.
        * Rate limit information is now included in the log.
* Source code
    + Moved PRAW scrapers into its own package.
    + Scrape settings for the basic Subreddit scraper is now cleaned within `Basic.py`, further streamlining conditionals in `Subreddit.py` and `Export.py`.
    + Returning final scrape settings dictionary from all scrapers after execution for logging purposes, further streamlining the `LogPRAWScraper` class in `Logger.py`.
    + Passing the submission URL instead of the exception into the `not_found` list for submission comments scraping.
        * This is a part of a bug fix that is listed in the Fixed section.
    + ASCII art:
        * Modified the args error art to display specific feedback when invalid arguments are passed.
    + Upgraded from relative to absolute imports.
    + Replaced old header comments with docstring comment block.
    + Upgraded method comments to Numpy/Scipy docstring format.
* `README`
    + Moved Releases section into its own document.
    + Deleted all media from master branch.
* Tests
    + Updated absolute imports to match new directory structure.
    + Updated a few tests to match new changes made in the source code.
* Community documents
    + Updated `PULL_REQUEST_TEMPLATE`:
        * Updated section for listing changes that have been made to match new Releases syntax.
        * Wrapped New Dependencies in a code block.
    + Updated `STYLE_GUIDE`:
        * Created new rules for method comments.
    + Added `Releases`:
        * Moved Releases section from main `README` to a separate document.

### Fixed

* Source code
    + PRAW scraper settings
        * **Bug:** Invalid Reddit objects (Subreddits, Redditors, or submissions) and their respective scrape settings would be added to the scrape settings dictionary even after failing validation.
        * **Behavior:** URS would try to scrape invalid Reddit objects, then throw an error mid-scrape because it is unable to pull data via PRAW. 
        + **Fix:** Returning the invalid objects list from each scraper into `GetPRAWScrapeSettings.get_settings()` to circumvent this issue.
    + Basic Subreddit scraper
        * **Bug:** The time filter `all` would be applied to categories that do not support time filter use, resulting in errors while scraping.
        * **Behavior:** URS would throw an error when trying to export the file, resulting in a failed run.
        * **Fix:** Added a conditional to check if the category allows for a time filter, and applies either the `all` time filter or `None` accordingly.

### Deprecated

* User interface
    + Removed the `--json` flag since it is now the default export option.

## v3.1.2 - February 05, 2021

### **SUMMARY**

* Added more directories within the `date` directory

---

### Added

* User interface
    + Scrapes will now be exported to sub-folders within the date directory.
        * `comments`, `redditors`, and `subreddits` directories are now created for you when you run each scraper. Scrape results will now be stored within these directories.
* `README`
    + Added new Derivative Projects section.

### Changed

* Source code
    + Minor code reformatting and refactoring.
    + The forbidden access message that may appear when running the Redditor scraper is now yellow to avoid confusion.
* Updated `README` and `STYLE_GUIDE`. 
    + Uploaded new demo GIFs.
* Made a minor change to PRAW credentials guide.

## v3.1.1 - June 27, 2020

### **SUMMARY**

* Added time filters for Subreddit categories

---

### Added

* User interface
    + Added time filters for Subreddit categories (Controversial, Top, Search).

### Changed

* Source code
    + Changed how arguments are processed in the CLI.
    + Performed DRY code review.
* `README`
    + Updated `README` to reflect new changes.
* Community documents
    + Updated `STYLE_GUIDE`.
        * Made minor formatting changes to scripts to reflect new rules.

## v3.1.0 - June 22, 2020

### **SUMMARY**

* *Major* code refactor
* Introduced logging capabilities
* Introducing the `scrapes` directory
* Aesthetic changes
    + New ASCII art
    + Added color to terminal output

---

### Added

* User interface
    + Scrapes will now be exported to the `scrapes/` directory within a subdirectory corresponding to the date of the scrape. These directories are automatically created for you when you run URS.

* Source code
    + Major code refactor. Applied OOP concepts to existing code and rewrote methods in attempt to improve readability, maintenance, and scalability.
    + Added log decorators that record what is happening during each scrape, which scrapes were ran, and any errors that might arise during runtime in the log file `scrapes.log`. The log is stored in the same subdirectory corresponding to the date of the scrape.
    + Added color to terminal output.
    + Integrating Travis CI and Codecov.

### Changed

* Source code
    + Replaced bulky titles with minimalist titles for a cleaner look.
    + Improved naming convention for scripts.
* Community documents
    + Updated the following documents:
        * `BUG_REPORT`
        * `CONTRIBUTING`
        * `FEATURE_REQUEST`
        * `PULL_REQUEST_TEMPLATE`
        * `STYLE_GUIDE`
* `README`
    + Numerous changes, the most significant change was splitting and storing walkthroughs in `docs/`.