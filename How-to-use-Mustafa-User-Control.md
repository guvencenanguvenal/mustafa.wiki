## Getting Started

If you don't create a component again, you can create own Mustafa User Control.

/usercontrol      *this directory for yourusercontrol.cr and example.ecr, example2.ecr ... files*

## What is Mustafa User Control

Mustafa User Control is a ECR system.

## How to create own Mustafa User Control

+Create ControlModul.cr file.
+Naming your user control module.
+Create class to definition your control.
+Create ECR file definition your control's view.

How to create user control

```crystal
module Bootstrap
  class Yourusercontrol < Mustafa::Core::Control
    init "Usercontrolecrfilename.ecr", { property1: String, property2: Bool }, "alert(\"your control's scripts.\")", { property1: "property1 default value" }
    # init(filename (String), properties (Hash), script (String !is not mandatory), properties_default_values (String !!is not mandatory))
  end

  ## another controls
  #
  #
end
```

Example;

```crystal
module Bootstrap
  class BootButton < Mustafa::Core::Control
    init "BootstrapButton.ecr", { id: String, class_val: String, type_val: String, text: String }, "", { id: "mustafaBootstrapButton", class_val: "btn btn-default", type_val: "submit", text: "Mustafa Bootstrap Button" }
  end

  class BootAlert < Mustafa::Core::Control
    init "BootstrapAlert.ecr", { id: String, class_val: String, role: String, text: String, dismissible: Bool }, "", { id: "mustafaBootstrapAlert", class_val: "alert alert-info", role: "alert", text: "Mustafa Alert!", dismissible: false }
  end

  class BootPanel < Mustafa::Core::Control
    init "BootstrapPanel.ecr", { id: String, class_val: String, heading_enable: Bool, heading: String, body: String }, "", { id: "mustafaBootstrapPanel", class_val: "panel panel-default", heading_enable: true, heading: "Mustafa Panel", body: "Mustafa Panel Body" }
  end
end
```

Example ECR files;

Button

```
<button type="<%=@type%>" class="<%=@class%>"><%=@text%></button>
```

Panel

```
<div class="<%=@class_val%>">
  <%- if @heading_enable -%>
  <div class="panel-heading">
    <h3 class="panel-title"><%=@heading%></h3>
  </div>
  <%- end -%>
  <div class="panel-body">
    <%=@body%>
  </div>
</div>
```

>Note: ECR files must be in ./Config::CONTROL_PATH/filename.ecr directory.

## How to use on View

You must include usercontrol on your view.

Example single include;

```crystal
include Bootstrap

### Some Code...

Core.loader.view(self, Viewclass) do |view|
    view.add_user_control("UserControlName", Bootstrap::BootButton) do |control|
        control.as(Bootstrap::BootButton).text = "Example Control"
    end
end
```

Example multiple include;

```crystal
include Bootstrap

### Some Code...

Core.loader.view(self, Viewclass) do |view|
    view.add_user_controls({ "Button" => Bootstrap::BootButton, "Panel" => Bootstrap::BootPanel })
end
```

Example include on view class;

```crystal
class Welcomeview < Core::View  
    init "Welcome.ecr"

    include Bootstrap

    def load
        @view_controls["Button"] = Bootstrap::BootButton.new.load("id", "btn btn-primary", "submit", "Text") #create with values
        ## OR
        @view_controls["Button"] = Bootstrap::BootButton.new
    end
end
```

## How to use on ECR files

You must use @view_controls["UserControlName"].

Example ECR file;

```
<%= @view_controls["Deneme"].to_s %> 
```