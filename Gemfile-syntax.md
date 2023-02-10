# [Gemfile syntax](https://bundler.io/guides/gemfile.html)

      + `source`

            source 'https://rubygems.org'

            # Gems here

            source 'https://gems.example.com' do
              # Gems from the alternative source here
              gem 'my_gem', '1.0'
              gem 'another_gem', '1.2.1'
            end

            # to fetch a single gem from a private gem server
            gem 'my_gem', '1.0', :source => 'https://gems.example.com'

            # included credentials as part of the source URL
            # Credentials in the source URL will take precedence over credentials set using `config`
            source "https://user:password@gems.example.com"

        Some gem sources require a username and password.

            $ bundle config https://gems.example.com/ user:password

        Git repositories are also valid gem sources, default is `main` branch. Or specify `:tag`, `:branch`, or `:ref`.

            gem 'nokogiri', :git => 'https://github.com/tenderlove/nokogiri.git', :branch => '1.4'

        To use an unpacked gem directly from the filesystem, use `path`:

            gem 'extracted_library', :path => './vendor/extracted_library'

            # to use multiple local gems
            path 'components' do
              gem 'admin_ui'
              gem 'public_ui'
            end

      + gem's version

            gem 'nokogiri'
            gem 'rails', '5.0.0'
            gem 'rack',  '>=1.0'

            # `~> 1.1` is identical to `>= 1.1` and `< 2.0`
            gem 'thin',  '~>1.1'

        `~> 2.0.3` is identical to `>= 2.0.3` and `< 2.1`

        `~> 2.2.beta` will match prerelease versions like `2.2.beta.12`

      + require gem

            # If a gem’s main file is different than the gem name, require it
            gem 'rack-cache', :require => 'rack/cache'

            # to prevent bundler requiring the gem, but still install it and maintain dependencies
            gem 'rspec', :require => false

        You will need to call `Bundler.require` in your application.

            require 'rspec'

      + group gem

            gem 'wirble', :group => :development
            gem 'debugger', :group => [:development, :test]

            group :test do
              gem 'rspec'
            end

      + specify the required version of Ruby

            ruby '1.9.3

        more specific with the `:engine` and `:engine_version`

            ruby '1.9.3', :engine => 'jruby', :engine_version => '1.6.7'