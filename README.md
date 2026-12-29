# 語音輸入 Chinese English Dictation

Voice typing for iPhone that handles Mandarin and English in the same sentence: https://s61001234.github.io/chinese-english-dictation/

- Google Gemini writes down the speech, in Traditional Chinese and English, with punctuation.
- Uses your own Gemini API key. The key, word list and recent texts stay in the browser. No key is stored in this project.
- 用說的修改: say what is wrong and Gemini corrects the text and remembers misheard names.
- 加截圖: look at up to three chat screenshots while talking, or have Gemini copy out who said what. Screenshots are not saved.
- My words and names: spellings to use for names and special terms.
- `vendor/opencc/` is OpenCC-JS (MIT), a safety net that turns any Simplified characters into Traditional.
