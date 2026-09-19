source "https://rubygems.org"

# Jekyll 4 + the Minimal Mistakes gem theme.
#
# NOT using the `github-pages` gem: it pins Jekyll 3.9 and a stack of old
# native gems (wdm, ffi) that will not build on modern Ruby. That means
# GitHub's own "deploy from branch" Pages build can't build this site --
# deploy with the Actions workflow in .github/workflows/ instead.
gem "jekyll", "~> 4.4"
gem "minimal-mistakes-jekyll", "~> 4.27"

group :jekyll_plugins do
  gem "jekyll-sitemap"
  gem "jekyll-gist"
  gem "jekyll-feed"
  gem "jemoji"
  gem "jekyll-include-cache"
end

# webrick left Ruby's stdlib in 3.0; `jekyll serve` needs it.
gem "webrick", "~> 1.8"

# Timezone data, which Windows does not ship.
gem "tzinfo-data", platforms: [:windows]
