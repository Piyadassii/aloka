source "https://rubygems.org"

# Match the Ruby 3.3 series supplied by Vercel's build image.
ruby "~> 3.3.0"

# Keep Jekyll 3 to preserve the existing site's rendering and Sass behavior.
gem "jekyll", "~> 3.10.0"
gem "minima", "~> 2.5"
gem "webrick", "~> 1.9"
gem "kramdown-parser-gfm", "~> 1.1"

# Load only the plugins used by this site. The github-pages bundle is not
# needed for Vercel builds and brings in unrelated themes and dependencies.
group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.15.1"
  gem "jekyll-paginate-v2", "~> 3.0"
  gem "jekyll-tagging", "~> 1.1"
  gem "jekyll-archives", "~> 2.3"
end
