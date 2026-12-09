# frozen_string_literal: true

source "https://rubygems.org"

# GitHub Pages builds this site with the github-pages gem, so use the same
# gem locally: `bundle exec jekyll serve` then matches what goes live.
gem "github-pages", "~> 233", group: :jekyll_plugins

group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
  gem "jekyll-redirect-from"
end

# Ruby 3 no longer bundles webrick, which `jekyll serve` needs.
gem "webrick", "~> 1.9"

# Windows has no zoneinfo files.
platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
gem "wdm", "~> 0.2", platforms: [:windows]
