# OrangeSQL product site

The promotion site for OrangeSQL: overview, details, how to use, FAQ and privacy policy.
English only, like OrangeSQL itself: do not add translated pages or a language switcher.
Plain HTML and CSS. No build step, no JavaScript, no cookies, no analytics.

## Deploy on Vercel

Import this repository, choose the framework preset **Other**, leave the build command empty, and deploy.
`vercel.json` gives clean addresses (`/faq` instead of `/faq.html`) and security headers.

## Preview on your computer

    npx serve .

## Editing

| File | Page |
|---|---|
| `index.html` | Overview |
| `details.html` | Product details |
| `how-to-use.html` | Walkthrough |
| `faq.html` | Questions and answers |
| `privacy.html` | Privacy policy |
| `styles.css` | All styling; colours are at the top |

The header and footer are repeated in every page, so change them in each file.
If you add analytics or a form, update the privacy policy, the footer line and the security policy in `vercel.json`.

The font is Instrument Sans, under the SIL Open Font License (`fonts/OFL.txt`).
Screenshots show made-up sample content, with numbers blurred.
