# Next.js + next-i18next template

A Next.js app translated with next-i18next in English, French and Spanish: localized routes, metadata, sitemap and robots.txt. Intlayer reads the same JSON files to fill the missing translations.

[Tutorial](https://intlayer.org/blog/nextjs-internationalization-using-next-i18next) · [Use next-i18next with Intlayer](https://intlayer.org/blog/intlayer-with-next-i18next) · [Intlayer on GitHub](https://github.com/aymericzip/intlayer)

## Get started

```sh
git clone https://github.com/aymericzip/next-i18next-template.git my-app
cd my-app
npm install
npm run dev
```

Open <http://localhost:3000>.

## Make it yours

| To                                  | Do this                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------ |
| Change a text                       | Edit the JSON files of [`src/locales`](./src/locales)                                |
| Translate missing texts             | `npx intlayer fill` ([AI provider setup](https://intlayer.org/doc/concept/cli/fill)) |
| Change the languages Intlayer fills | Edit `locales` in [`intlayer.config.ts`](./intlayer.config.ts)                       |

## Why add Intlayer

- You keep your next-i18next code and your JSON files.
- Missing translations are filled by the AI provider you choose, with your own key.
- The [compatibility adapter](https://intlayer.org/doc/compatibility/next-i18next) can later run the next-i18next API on Intlayer, without rewriting your components.

[Read more about Intlayer](https://intlayer.org/doc/why)

## Going further

- [Tutorial: Next.js with next-i18next](https://intlayer.org/blog/nextjs-internationalization-using-next-i18next)
- [Migrate from next-i18next to Intlayer](https://intlayer.org/doc/migration/next-i18next)
- [Discord](https://discord.gg/7uxamYVeCk) for questions, [GitHub issues](https://github.com/aymericzip/intlayer/issues) for bugs
