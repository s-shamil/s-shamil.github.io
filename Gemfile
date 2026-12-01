source 'https://rubygems.org'

gem 'jekyll'

# Plugins loaded by the site (keep in sync with `plugins:` in _config.yml)
group :jekyll_plugins do
    gem 'jekyll-email-protect'
    gem 'jekyll-feed'
    gem 'jekyll-github-metadata'
    gem 'jekyll-link-attributes'  # opens external links in a new tab (rel="external nofollow noopener")
    gem 'jekyll-paginate-v2'
    gem 'jekyll-scholar'
    gem 'jekyll-sitemap'
    gem 'jekyll-terser', :git => "https://github.com/RobertoJBeltran/jekyll-terser.git"  # minifies JS
    gem 'jekyll-twitter-plugin'
    gem 'jemoji'
end

# Standard-library gems that newer Ruby versions no longer bundle by default
group :other_plugins do
    gem 'observer'       # used by jekyll-scholar
    gem 'ostruct'        # used by jekyll-twitter-plugin
end
