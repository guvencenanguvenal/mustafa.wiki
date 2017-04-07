## Getting Started

Add directory under ./src/yourproject

/model      *this directory for yourmodel.cr files*

/view       *this directory for yourview.cr and view.ecr files*

/controller *this directory for yourcontroller.cr files*

## Model

Model is point which is DB connction. This class has method to use to controller.

Example for model;

```crystal
class Welcomemodel < Core::Model
  init Welcomemodel, Core::Model::Scope::Singleton

  def hello
    puts "hello"
  end
end
```

hello method is called controller. Method doesn't call direct.

*Entity model is developing*


## Controller

Controller is base class on Mustafa MVC. This class is router for application. It call model and show view.

Example for controller;

```crystal
class Welcomecontroller < Core::Controller
  init Welcomecontroller

  action "index" do
  
    Core.loader.library(Customlib) do |library|
      library.as(Customlib).foo
    end
  
    Core.loader.model(Welcomemodel) do |model|
      model.as(Welcomemodel).hello
    end
  
    Core.loader.view(self, Welcomeview)
  end
end
```
*init is macro which initialize controller for Mustafa*

*action is macro to create your controller actions*

"index" is action name. Action name must be unique. If you define same name action, second action is not useable.

*load_view is macro to load your view*
 
Load View has two parameter. First parameter is view class name, second parameter is View's params.

load_view View_class_name, param1, param2, param3 .....


## View

View is your visible component.

If your view is base view (non_parametric, only html or text), you can use init_base_view class_name, "filename.ecr" on controller's ".cr" file.

```crystal
init_base_view Welcomeview, "Welcome.ecr"

class Welcomecontroller < Core::Controller
  init Welcomecontroller

  /**something**/
end
```

Or you can create your complex views;

```crystal
class Welcomeview < Core::View
  init "Welcome.ecr"
  
  def load
    if (view_params["key"] == "value")
      puts "hello"                      #put hello on terminal
    end
  end
end
```

*init is macro which initialize your view on Mustafa MVC*

*load method is abstract method on Core::View. You must define this method. Load method execute before load your view.*