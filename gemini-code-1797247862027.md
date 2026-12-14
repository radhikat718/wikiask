# Wikiask

Ask a question by typing or speaking and get the Wikipedia sentences that answer it, with a link to the source article. Everything runs in the browser with no backend and no API key.

## Features

- **Question-to-Sentence Extraction:** Searches Wikipedia, scores sentences with keyword matching, stemming, bigrams, and definitional/date/numeric heuristics, and highlights matched terms.
- **Autocomplete, Section Jumps & Follow-Ups:** Live Wikipedia OpenSearch suggestions as you type, clickable section jump pills, and auto-generated follow-up question chips.
- **Voice Input & Audio Read-Aloud:** Speech-to-text voice search and built-in text-to-speech (`Listen`) while keeping answers cleanly formatted as text.
- **10 Languages & Simple English:** Supports English, Hindi, Kannada, Tamil, Telugu, Malayalam, Spanish, French, German, and Portuguese, plus one-click language switching and Simple English mode.
- **Compare, Disambiguate & Explore:** Side-by-side topic comparisons (`Python vs Java`), disambiguation choices, article timelines, **On this day**, **Featured article today**, **Surprise me**, and a **Guess the article** quiz with streak tracking.
- **Themes, Bookmarks & PNG Quote Cards:** Switch between **Warm Paper**, **Cool Slate**, and **True OLED Black** themes, adjust reading font size (`A−` / `A+`), save answers locally, and export 2x high-DPI PNG quote cards.
- **Shareable & Offline-Ready:** Every search updates the URL hash for easy sharing, with recent questions, bookmarks, and cached responses stored locally.

## Run Locally

Open `index.html` directly in any modern browser.

## Deploy with GitHub Pages

1. Push `index.html` and `README.md` to the root of a public GitHub repository.
2. Open **Settings > Pages**.
3. Under **Build and deployment > Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo>/`.

## Notes

- Voice input uses the browser's `SpeechRecognition` API (supported in Chrome, Edge, and Safari).
- Questions are sent directly to Wikipedia's public MediaWiki and REST APIs. Bookmarks, recent searches, theme, and language preferences stay on your device.

## Credits and Licenses

Answers come from Wikipedia and are available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each answer links to its source article. Wikiask is not affiliated with the Wikimedia Foundation.