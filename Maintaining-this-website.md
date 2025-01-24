

## Website overview

This website is written with Hugo. Hugo is a system for writing website content mostly in markdown (.md files) and _rendering_ those files into html and css that a browser can make sense of.

All the markdown and other content of the website lives in this github repo. The website is also _served out of_ this repo, in a separate branch. A process is set up so that every time you push a change to the main branch, Hugo looks at all your markdown and other content, renders it to html, and pushes it to our website-serving branch called `gh-pages`.

To edit the website, clone this repo to your computer, make changes, and push changes in a commit to the main branch. To edit this website the fast way, you can also just navigate to the page you're trying to edit _on github.com_ and click the pencil icon to make changes and push a commit to main.

If your changes don't change the website, probably something has gone wrong with the Hugo deployment. You can click on the `Actions` tab in github to see if there's an error message, but if you can't figure it out you should just ask Brendan.


## Updating the theme

This website uses the [clean white theme](https://github.com/zhaohuabing/hugo-theme-cleanwhite).

Run these commands from a terminal if you want to update clean white for some reason (you don't need to do this often, if ever).

```
cd themes/cleanwhite
git pull
cd ../..
git add -A
git commit -m "update theme"
git push
```