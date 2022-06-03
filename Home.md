# Staticz
Staticz is a Ruby tool allowing you to write a small website project in haml, sass, scss and js, and compile everything into static files before uploading them to a static server. This project takes a lot of inspiration from Ruby on Rails.

# Requirements
[Ruby 3.1.0 or newer](https://www.ruby-lang.org/) (not tested on older versions)

# Installation

Manual: `gem install staticz`
or using bundler: `gem "staticz", "~> 1.0.7"`

# Usage
## Create new project
Create a new project by running
```
staticz new [name]
```

## Develop website
To make development as easy as possible, you can run a dev server with
```
staticz server
```
Whenever a file is saved, it will rebuild the files, so with a reload on the page you can immediately see what your changes did.

To print out the manifest, run `staticz manifest`. It will also tell you the resource paths, more about that in [resource paths](https://github.com/OfficialPhilcomm/staticz/wiki/Helpers#resource-paths).

## Build
You can build the project with `staticz build`. All files included in the manifest will be built and put into the `build` folder. In a CI workflow, you can then take the build files and push them to a static website server.
