## Tips

### How to add a new piece set

- Place SVG-formatted files under `assets/img/p`.
- Add a case object to `src/main/scala/com/mogproject/mogami/frontend/model/PieceFace.scala`.
- Add a Japanese translation to `PIECE_GRAPHIC_OPTIONS` in `src/main/scala/com/mogproject/mogami/frontend/view/i18n/MessagesJapanese.scala`.

**Credit Description (Optional)**

- Add a URL to `src/main/scala/com/mogproject/mogami/frontend/FrontendSettings.scala`.
- Update `ABOUT_CONTENT` in `src/main/scala/com/mogproject/mogami/frontend/view/i18n/MessagesJapanese.scala` and `src/main/scala/com/mogproject/mogami/frontend/view/i18n/MessagesEnglish.scala`.
- Update license information: https://github.com/mogproject/mog-playground/wiki/Licenses
