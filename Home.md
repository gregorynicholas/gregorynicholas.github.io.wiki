# WIKI

wiki for gregorynicholas.github.com

[![circleci-build-status:gh-pages](https://circleci.com/gh/gregorynicholas/gregorynicholas.github.io/tree/gh-pages.svg?style=svg&circle-token=a285ca9fa80fc3c40ec4d61d4e5c5bed0d35bfeb)](https://circleci.com/gh/gregorynicholas/gregorynicholas.github.io/tree/gh-pages)

***


### github pages

- https://pages.github.com

*jekyll reference*

- https://github.com/jekyll/jekyll/wiki
- https://github.com/jekyll/jekyll/tree/docs-terminal-style
- http://jekit.codeforamerica.org
- blogging with jekyll:
    - https://help.github.com/articles/using-jekyll-as-a-static-site-generator-with-github-pages/
- *pages gem*
    - https://github.com/github/pages-gem
    - `Gemfile`:  `gem 'github-pages', group: :jekyll_plugins`
    - `$`:  `bundle exec github-pages versions`
    - `github-pages health-check`
        - health-check: https://github.com/github/pages-health-check
    - updating:
        - `$`:  `gem update github-pages`
- *jekyll plugins*
    - https://help.github.com/articles/adding-jekyll-plugins-to-a-github-pages-site/
    - https://pages.github.com/versions/
    - repository metadata:
        - https://github.com/jekyll/github-metadata
    - mentions-on-github-pages
        - https://help.github.com/articles/mentions-on-github-pages/
    - *themes*
        - https://github.com/pages-themes
        - cayman:  https://github.com/pages-themes/cayman
        - `_config.yml`
            - `theme: jekyll-theme-cayman`
            - `title: [The title of your site]`
            - `description: [A short description of your site's purpose]`

***

### github profiles

*user profile*

- viewing contributions:
    - https://help.github.com/articles/viewing-contributions-on-your-profile/


***

### travis-ci

*builds*

- deploying github pages:
    - https://docs.travis-ci.com/user/deployment/pages/
- customizing builds:
    - https://docs.travis-ci.com/user/customizing-the-build/#Customizing-the-Build-Step

```yaml

deploy:
  provider: pages
  skip_cleanup: true
  github_token: $GITHUB_TOKEN # Set in travis-ci.org dashboard
  on:
    branch: master
```

***