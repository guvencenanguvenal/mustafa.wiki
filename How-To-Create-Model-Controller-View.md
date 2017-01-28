##Getting Started

Add directory under ./src/yourproject

/model      *this directory for yourmodel.cr files*

/view       *this directory for yourview.cr and view.ecr files*

/controller *this directory for yourcontroller.cr files*

##Model

Model is point which is DB connction. This class has method to use to controller.

Example for model;

 ```
class Welcomemodel < Core::Model
  def hello
    puts "hello"
  end
end
```

hello method is called controller. Method doesn't call direct.

*Entity model is developing*


##Controller

Controller is base class on Mustafa MVC. This class is router for application. It call model and show view.

Example for controller;

 ```
class Welcomecontroller < Core::Controller
  init Welcomecontroller

  load_model "Welcomemodel"

  action "index" do
    welcomemodel.hello  #put terminal hello before load view
    load_view Welcomeview, "Mustafa'ya Hosgeldin"
  end
end
```
*init is macro which initialize controller for Mustafa*

*action is macro to create your controller actions*

"index" is action name. Action name must be unique. If you define same name action, second action is not useable.

*load_view is macro to load your view*
 
Load View has two parameter. First parameter is view class name, second parameter is View's params.

load_view View_class_name, param1, param2, param3 .....


##View

View is your visible component.

If your view is base view (non_parametric, only html or text), you can use init_base_view class_name, "filename.ecr" on controller's ".cr" file.

 ```
init_base_view Welcomeview, "Welcome.ecr"

class Welcomecontroller < Core::Controller
  init Welcomecontroller

  /**something**/
end
```

Or you can create your complex views;

```
class Welcomeview < Core::View
  init "Welcome.ecr", name

  def load
     Library.log.add("Call welcomeview")
  end
end
```

*init is macro which initialize your view on Mustafa MVC*

*load method is abstract method on Core::View. You must define this method. Load method execute before load your view.*
