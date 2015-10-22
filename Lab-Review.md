#Formal Affair RAILS!

##Lab Review

###Lab Focus

* create 3 forms using each of the Rails standards. `form_for`, `form_tag`, and regular HTML `<form>`.
* Learn how to protect against CSRF (Cross-Site Request Forgery).

The lab is already setup with the Models, and Controllers. Your focus is to create the three forms and add the ```protect_from_forgery with: :exception``` to the ApplicationController.

##CSRF
* Cross-Site Request Forgery is a type of attack that occurs when a malicious website or program use's the Users Browser to perform unwanted action on a trusted site that the user is already authenticated on.
1. An example of a CSRF attack is: 
	+ Lets say you are logged into your bank's website.
	+ The bank website has a form that is used to transfer money from your account to another account.
	+ Without logging out you go to another website, except this website is <b>EVIL</b> and has an <b>EVIL</b> form on it.
	+ The evil form is automatically clicked by Javascript and bam, you just transferred the evil website some $$$$$.
	+ This happens because, while the evil website cannot see your cookies, the cookies associated with your bank are still sent along with the request.
2. The Solution:
	+ We introduce a required security token that our site knows but other sites don't know.
	+ We include the security token in requests and verify it on the server. 
3. How to do it!?!?!?
	+ Add one line to your ApplicationController
	+ ```ruby protect_from_forgery with: :exception ```
	+ This line makes it so that when you use ```form_for``` and ```form_tag``` a CSRF token is automatically added to your form.

	
## Forms

#### Babies - ```form_for```
* Since the controller is already setup with the instance variable of ```@baby``` we can go straight to building the form.
* Inside of the '_form.html.erb' file you need to construct a form using ```form_for```
* It is important to mention that a ```form_for``` is used to bind a form to a model object.
* Each form element would corrospond with an attribute of the model object. In this case ```@baby``` has a `first_name`, `last_name`, `weight`, `birth_date`.
* Using this Rails form helper automatically inserts a CSRF token.

Example SYNTAX:
```ruby 
<%= form_for @article, url: {action: "create"}, html: {class: "nifty_form"} do |f| %>
  <%= f.text_field :title %>
  <%= f.text_area :body, size: "60x12" %>
  <%= f.submit "Create" %>
<% end %>
```

#### Concrete - ```form_tag```
* The Controller is also setup for these forms. You will get the instance variable of ```@concrete```
* You must create two forms.
	1. 'new.html.erb' form should take user input for each of the concrete objects attributes.
	2. 'edit.html.erb' form should display the current values of the concrete instance and submit should update that specific instances attributes.
* ```form_tag``` simply creates a form.
* You explicitly tell the form the path and the method.
* Using this Rails form helper automatically inserts a CSRF token.


Example SYNTAX: 
```ruby 
<%= form_tag("/search", method: "get") do %>
  <%= label_tag(:q, "Search for:") %>
  <%= text_field_tag(:q) %>
  <%= submit_tag("Search") %>
<% end %>
```

#### Searches - ```html <form> </form>```
* This is using regular HTML form tags ```<form>```
* This form is submitting a POST request to a NON-restful route of ```/searches```.
* The CSRF token is NOT automatically added like in the previous two forms.

Example SYNTAX:
```ruby
<form action="/searches" method="post">
  <input name="authenticity_token" type="hidden" value="<%= form_authenticity_token %>" />
  <input type="text" name="q">
  <input type="submit" value="Search">
</form>
```
