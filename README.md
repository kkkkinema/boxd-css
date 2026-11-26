# boxd-css

i mostly use letterboxd on desktop and sometimes the default text is just kinda hard to read, especially long reviews. so i made this to make it more comfortable to look at.

this was vibecoded for my own use so dont expect updates if letterboxd changes their site and breaks it later. feel free to edit or fix it yourself.

## screenshots

![film page](screenshots/01-film-page.png)
![reviews](screenshots/02-reviews-feed.png)
![single review](screenshots/03-single-review.png)
![profile](screenshots/04-profile-page.png)

## how to use

- **zen / arc boosts:** copy [`letterboxd-editorial.css`](letterboxd-editorial.css) and paste it into a boost for `letterboxd.com`.
- **stylus (chrome / firefox / edge):** open [`letterboxd-editorial.user.css`](letterboxd-editorial.user.css) and click Raw, stylus should ask to install it. or just paste the normal css file manually.
- **safari (userscripts):** paste [`letterboxd-editorial.css`](letterboxd-editorial.css) targeting `https://letterboxd.com/*`.

## fonts (optional)

you dont have to install anything, it falls back to letterboxd's own fonts just fine (the screenshots above are using the fallback fonts too).

if you want to try the fonts i originally set up for this, download these from google fonts and install them on your pc:
- [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans)
- [Newsreader](https://fonts.google.com/specimen/Newsreader)

also in private/incognito windows some fonts wont change for some reason (browser blocks local fonts or something), so itll just use the fallback fonts there.
