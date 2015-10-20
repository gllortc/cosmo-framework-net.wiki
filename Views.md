In Cosmo, a **View** is an element that can be send to a client (_browser_) to represent anything representable with HTML. There are three types of views.

## What is a _View_?

A view is, basically, something representable in a client browser. 

A view is created with controls (implementations of ```Cosmo.UI.Controls.Control```) and, when a client request the view, starts a life-cycle, which calls methods that the view must implement:

### InitPage

This is the first method called and usually the page construction is placed here.

### FormDataReceived

If a request for the view is a _postback_ from a form (```FormControl```), this method is called and via parameters the form with the data received is provided.

### FormDataLoad

### LoadPage

## Types of View

Currently there are three distinct types of views, each one created for specific representation of data:

### PageView

A PageView (```Cosmo.UI.PageView```) is a complete page, which can contain controls, _Modal Views_ and/or _Partial Views_.

### ModalView

A ModalView (```Cosmo.UI.ModalView```) is a page created to be shown as a modal _form_.

A ModalView can be created in two ways:

#### Way 1

This way is for modal views which have a constant creation parameters. For example, imagine a modal form to upload files to a document.

### PartialView

A PartialView (```Cosmo.UI.PartialView```) is a content that can be shown as a part of another page (or modal form). It is useful for create refreshable regions (for example, a list). 