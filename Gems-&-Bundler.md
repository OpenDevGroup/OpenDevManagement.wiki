# Gems & Bundler overview

Gems are self contained ruby libraries that provide additional functionality to ruby applications. Rails uses the [bundler gem](http://bundler.io) for dependency management. Gems are acquired from https://rubygems.org. 

Within a Rails application, required gems are listed in the `Gemfile`. Here we can list which gems we require for our application, and which version of said gems we want to use. We can also list gems for specific application environments (development, test & production) using 'groups'. 

**Gems are not packaged within the application**. Rather, after running your `git clone` you should then run `bundle install` to automatically download and install all application dependencies onto the host system. This will install the required gems at their versions listed in `Gemfile.lock`. `Gemfile.lock` is an auto generated file created and updated when you run various `bundle` commands. It should not be edited manually. It also explicitly includes any dependancies for the gems themselves.  

When you run `bundle update`, Bundler attempts to install the latest version of all required gems that don't have specific version requirements listed in the `Gemfile` and updates `Gemfile.lock`. Potentially, this can introduce incompatibilities and discrete errors can surface and is something I generally avoid unless I have a specific need to update a gem. 

Once installed via the `bundle install` command, gems are available to all applications using the same version of ruby. I'd recommend looking into [rbenv](https://github.com/sstephenson/rbenv) for managing ruby versions. 

## Gems we're using in this project

### Asset pipeline

We're using the following gems to handle asset compilation, preprocessing, minifying, importing major libraries and so. `therubyracer` in particular is worth reading up on. 

1. `gem 'sass-rails', '~> 5.0'`
2. `gem 'uglifier', '>= 1.3.0'`
3. `gem 'coffee-rails', '~> 4.1.0'`
4. `gem 'haml'`
5. `gem 'therubyracer', platforms: :ruby`
6. `gem 'jquery-rails'`

With these gems listed in the installed we can use Rails default `rails generate` (aliased to `rails g`) tasks to create boilerplate assets in the correct formats (`haml` files instead of `erb` etc). 

### Testing

  1. `gem 'rspec'`
  2. `gem 'rspec-rails', '~> 3.0'`
  3. `gem 'selenium-webdriver', '~> 2.44.0'`
  4. `gem 'capybara'`

Testing is a big subject and I'd recommend doing your own research in to this, alongside the project. 
We're using [Rspec](http://rspec.info) as the primary test framework. Rspec is comprised of a number of components, initially I'd recommend reading up on [Rspec-Core](http://rspec.info/documentation/3.2/rspec-core/) to get an idea of how tests should be written. 

Additionally we're using [Capybara](https://github.com/jnicklas/capybara) with the [Selenium Webdriver](http://docs.seleniumhq.org/projects/webdriver/) as our acceptance testing framework. Using these components we can describe ['features'](http://www.relishapp.com/rspec/rspec-rails/docs/feature-specs/feature-spec) of the application using the Capybara DSL. These tests describe how specific interface features of the application (logging in, creating a project etc) should work, and provide an automated way to verify that using selenium with either headless or full browser instances. 

Since we've included and installed Rspec into the application, assets (models, scaffolds etc) generated using the `rails g` command should automatically create boilerplate spec files in the `spec/` directory.  

### Other gems of note

There are a few more gems listed in the `Gemfile` that I'll not get into just yet, but a couple of others of note at the moment are: 

1. `gem "puma"` - The [Puma](http://puma.io) web server is a multithreaded ruby application server which replaces the default `Webrick` used by Rails applications. Prior to January this year, Unicorn was the generally recommend web server for Rails applications. However after a slow client attack that could by exploited against the Unicorn web server was discovered, it's now considered prudent to use Puma instead. You can read more on Puma configuration [here](https://devcenter.heroku.com/articles/deploying-rails-applications-with-the-puma-web-server)

2. `gem 'rails_12factor'` - Adds support for some Heroku platform specific features, inline with the ideas discussed [here](http://12factor.net) (definitely worth a read). 

3. `gem 'jbuilder', '~> 2.0'` - DSL for creating JSON data structures (Rails default gem) - https://github.com/rails/jbuilder