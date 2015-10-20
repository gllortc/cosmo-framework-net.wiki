A ModalView (```Cosmo.UI.ModalView```) is a page created to be shown as a modal _form_.

A ModalView can be created using two methods:

### Method 1

This way is for modal views which have a constant creation parameters. 

> For example, imagine a modal form to upload files to a document, which is created in a [[PageView]]. In this view, we receive the parameters to show the document and, in fact, we have all we need to show the modal form.

This scenario is the most easy to develop. In tge main view ([[PageView]]), on InitPage event, 
