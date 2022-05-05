# Manifest
The manifest describes how to build the project. To give you as much control as possible, you have to define everything manually.

It is defined in the `manifest.rb`. Here is an example of how it might look like:
```ruby
Staticz::Manifest.define do
  haml :index

  sub :css do
    sass :main
  end

  sub :scripts do
    js :toggle_nav
  end
end
```

These are the different methods to define a file:
- `haml`, defines a `.haml` file, which will compile into a `.html` file
- `sass`, defines a `.sass` file, which will compile into a `.css` file
- `scss`, defines a `.scss` file, which will compile into a `.css` file
- `js`, defines a `.js` file
- `coffee`, defines a `.coffee` file, which will compile into a `.js` file
- `react`, defines a `.js` file, which contains a react component. More information incoming
- `file`, defines any other file you just wanna copy over to your build.

There is one more method, which is `sub`. It defines a subdirectory. You can nest as many directories as you want.
