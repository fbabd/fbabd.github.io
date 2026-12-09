# Matches the Jekyll version and plugins GitHub Pages uses to build the live site.
source "https://rubygems.org"

# 232+ brings Jekyll 3.10 and Liquid 4.0.4, which run on Ruby 3.2 and newer
# (including Homebrew's Ruby 4.x). The pin stops Bundler from quietly falling
# back to an older release that crashes with "undefined method 'tainted?'".
gem "github-pages", ">= 232", group: :jekyll_plugins

# Needed to run `jekyll serve` on Ruby 3.0 and newer.
gem "webrick", "~> 1.8"

# Ruby 3.4+ and 4.x no longer ship these by default; Jekyll and its plugins
# still load them. Harmless on older Rubies.
gem "base64"
gem "bigdecimal"
gem "csv"
gem "logger"
gem "ostruct"

# Silences the "To use retry middleware with Faraday v2.0+" warning.
gem "faraday-retry"
