## Getting Started

Add directory under ./src/library

## Create Custom Library

Create a crystal class inherit Core::Library and call init macro. Choose your library's scope or use default scope (Request scope).

for example;

```crystal
class Customlib < Core::Library
  init Customlib  #request scope

  def foo
    puts "selam ben kütüphane"
  end
end
```
Choose singleton scope;

```crystal
class Customlib < Core::Library
  init Customlib, Core::Library::Singleton

  def foo
    puts "selam ben kütüphane"
  end
end
```

## Use Custom Library on Controller

You can use your custom libraries on controller with loader.

```crystal
class Welcomecontroller < Core::Controller
  init Welcomecontroller

  action "index" do
    Core.loader.library(Customlib) do |library|
      library.as(Customlib).hello
    end
    
    #OR

    library = Core.loader.library(Customlib)
    library.as(Customlib).hello
  end
end
```

You can load once multiple libraries.

```crystal
class Welcomecontroller < Core::Controller
  init Welcomecontroller

  action "index" do
    Core.loader.library([Customlib, Library::Crypto]) do |library|
      library[Customlib].as(Customlib).foo
      #.......
      library[Library::Crypto].as(Library::Crypto).func
    end
  end
end
```