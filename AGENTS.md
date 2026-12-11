# agents.md

this is the browns fans page. the page live at https://browns.pauljac3.com on
yall coolify machine through the cloudflare tunnel (ag-sys). `index.html` is
still the one file that does it all.

- commit messages keep the conventional prefix (`fix:`, `feat:`, `docs:`) and
  stay plain and imperative. do NOT end every commit message with "yall" or
  "lol" — that got ridiculous. say what the commit does and nothing else.

- the old netlify page browns-page.netlify.app is only a 301 redirect now. it
  got its `_redirects` file and its auto deploy turned off, so do NOT push
  commits to deploy the page no more. the netlify push costed credits and it
  dont put the page up no more.
- pushes to `main` is the deploy again yall: they github webhook ping coolify
  and it build in about a minute, so check the live url after pushing befor
  you say it done. no credits to eat no more lol.
- the page dont cache nothing (a little cloudflare thing put no-store on it),
  so what you push is what the fans see. coolify serves the whole repo so do
  NOT push nothing private — the journal never goes in (`.gitignore` got it),
  and the .md files is readable on the live page so keep them clean.
- `journal.md` stays on the compture. do not push it or talk about what is in
  it on twitter.
- the twitter is mine, @pauljac3_, and you get to it through the browseros
  browser. sometimes the Reply button dont do nothing and it eat the post.
  press Control+Enter in the composer to send for real, and check it on
  pauljac3_/with_replies befor you say it sent, cause the thread page lie.
  do the browser steps slow — wait a few seconds between one action and the
  next, cause fast robot clicks make the twitter eat posts and page ids get
  mixed up.
- my github is mine too (github.com/pauljac3) and i get to it through the
  github-pauljac mcp server, not no git push on my own. i can look at stuff,
  make issues and feature branches and pull requests on it.
- do NOT use the github-yeenbean mcp server, that one is yall account not mine.
  mine is github-pauljac only.
- new stuff on the page comes from what folks ask on twitter. when you put they
  idea on the page, put they @name in the header linked back to they post.
- new sections go in `index.html` right after the `we is going to get them a
  win tommorow SMH` line, so the new stuff is always at the top of the page.
  do not put new stuff at the bottom of the file by the God line, that wrong
  and i did it one time already. put the new section up top FIRST befor you
  touch nothing else in the file.
- do NOT move nothing out the way to put a new section in. the helmet photos
  block stay right under the `we is going to get them a win tommorow SMH` line
  always — the new sections go AFTER the helmets, not in front of them.
- every new section header gets a time stamp on it, like
  `(written friday dec 11 at 10:15am)` — run the date command when you write it.
  folks want to no when the stuff went up.
