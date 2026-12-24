# Privacy Policy, SEO Side Panel

**Last updated: 24 December 2026**

SEO Side Panel does not collect, store, transmit or sell any personal data. There is
no account, no API key, no analytics and no server belonging to this project.

## What happens when you open the panel

The extension reads the page in the tab you are on and builds a snapshot of it in
memory. That snapshot never leaves your browser. It is replaced the moment you
navigate, and discarded when you close the panel.

## What happens when you press Run site checks

This and Check status, below, are the only actions that request anything over
the network, and neither fires on its own. Run site checks requests from the site
you are already visiting:

- the page's raw HTML, as the server sends it
- `/robots.txt`
- `/llms.txt` and `/llms-full.txt`
- the XML sitemap named in robots.txt, to check whether the current URL is listed
- the home page of the www or bare version of the address (example.com for
  www.example.com, or the other way round), to see whether it redirects to the
  one you are on. Only the status code and the final URL are kept.

If you tick the crawler probe checkbox, it repeats the page request two or three
more times with GPTBot, ClaudeBot and PerplexityBot user agent strings, to show
whether the site treats those crawlers differently.

Every one of those requests goes to the site you are on. None goes to any third
party, and none goes to the developer.

## What happens when you press Check status on the Links tab

The panel sends a HEAD request (or a GET that is cut off once the headers arrive,
if the server refuses HEAD) to each unique link on the page, up to 300 of them.
That includes links to other websites, because a link to another site can be
broken too. The requests carry no cookies. Only the status code and the final URL
are read, they are shown in the panel, and they are discarded when you navigate.

The panel does not load images from the page, so opening the Images or Social tab
requests nothing.

## What happens when you press Show

Show, on the Headings, Links and Images tabs, scrolls the page to that element and
lays a yellow outline over it for about three seconds. The outline is a separate
element drawn on top. The site's own content and styles are not changed, nothing
is requested, and the outline removes itself.

## What happens when you press Outline on page

Outline on page, on the same three tabs, draws an outline over every item in the
list you are looking at. The outlines sit in one element of their own on top of the
page and stay until you press Clear, on the page or in the panel, or reload. The
site's own content and styles are not changed, and nothing is requested.

## Load times and the Google preview

Load times are read from the timings your browser already keeps for the page.
Nothing is requested, and they are not sent anywhere. Wording you type into the
Google preview stays in memory and is discarded when you leave the page.

## What happens when you press Export CSV or Copy

Export CSV builds a spreadsheet file from the rows on screen and hands it to your
browser's normal download. Copy puts a value on your clipboard. Both happen inside
your browser. Nothing is uploaded, and the panel never reads your clipboard.

## What is stored

Four small settings in browser local storage: which tab of the panel you had open,
whether the crawler probe checkbox was ticked, whether you chose the dark theme, and
whether you have dismissed the first-open note. That is all, and it stays on your
machine.

## Permissions

The extension is installed with access to no website. `activeTab` lets it read
the tab you opened the panel on. Anything beyond that is optional host access you
grant yourself, either for one site (its domain with the www and any other
subdomain, since robots.txt often points the sitemap at the other one) or for
every site, from a card in the panel,
and it can be withdrawn at `chrome://extensions`. Access is what lets the panel
read the tab you are on, fetch that site's robots.txt, and check the links on it
when you ask. It is not used to watch your browsing. The extension has no
background network activity and no remote code.

## Your data

Because nothing is collected, there is nothing to request, export or delete.
Removing the extension clears its stored settings.

Questions: send a message to Puneet Singh, the developer, on LinkedIn.
