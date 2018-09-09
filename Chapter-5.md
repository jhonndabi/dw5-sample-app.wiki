### Section 5.1.1

##### 1) It’s well-known that no web page is complete without a cat image. Using the command in Listing 5.4, arrange to download the kitten pic shown in Figure 5.3.8

```
curl -OL cdn.learnenough.com/kitten.jpg                                                                                   │
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current                                                                                              │
                                 Dload  Upload   Total   Spent    Left  Speed                                                                                                │
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0                                                                                               │
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0                                                                                               │
100  138k  100  138k    0     0  56945      0  0:00:02  0:00:02 --:--:--  106k 
```

##### 2) Using the mv command, move kitten.jpg to the correct asset directory for images (Section 5.2.1).

`mv kitten.jpg app/assets/images`

##### 3) Using image_tag, add kitten.jpg to the Home page, as shown in Figure 5.4.

```
<%= image_tag("kitten.jpg", alt: "Kitten") %>
```

### Section 5.1.2

##### 1) Using code like that shown in Listing 5.10, comment out the cat image from Section 5.1.1.1. Verify using a web inspector that the HTML for the image no longer appears in the page source.

`app/views/static_pages/home.html.erb`
```
<%#= image_tag("kitten.jpg", alt: "Kitten") %>
```

```
<div class="container">
  <div class="center jumbotron">
    ...
  </div>

  <a href="http://rubyonrails.org/"><img alt="Rails logo" src="/assets/rails-c094bc3a4bf50e5bb477109e5cb0d213af27ad75b481c4df249f50974dbeefe6.png"></a>
</div>
```

##### 2) By adding the CSS in Listing 5.11 to custom.scss, hide all images in the application—currently just the Rails logo on the Home page). Verify with a web inspector that, although the image doesn’t appear, the HTML source is still present.

`app/assets/stylesheets/custom.scss`
```
...

img {
  display: none;
}
```

```
<div class="container">
  <div class="center jumbotron">
    ...
  </div>

  <a href="http://rubyonrails.org/"><img alt="Rails logo" src="/assets/rails-c094bc3a4bf50e5bb477109e5cb0d213af27ad75b481c4df249f50974dbeefe6.png"></a>
</div>
```

### Section 5.1.3

##### 1) Replace the default Rails head with the call to render shown in Listing 5.18. Hint: For convenience, cut the default header rather than just deleting it.

`app/views/layouts/application.html.erb`
`before`

```
...
  <head>
    <title><%= full_title(yield(:title)) %></title>
    <%= csrf_meta_tags %>
    <%= stylesheet_link_tag    'application', media: 'all',
                               'data-turbolinks-track': 'reload' %>
    <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
    <%= render 'layouts/shim' %>
  </head>
...
```
`after`
```
...
  <head>
    <title><%= full_title(yield(:title)) %></title>
    <%= render 'layouts/rails_default' %>
    <%= render 'layouts/shim' %>
  </head>
...
```
##### 2) Because we haven’t yet created the partial needed by Listing 5.18, the tests should be red. Confirm that this is the case.

`rails test`

```
Finished in 3.05572s
│5 tests, 0 assertions, 0 failures, 5 errors, 0 skips

```

##### 3) Create the necessary partial in the layouts directory, paste in the contents, and verify that the tests are now green again.

`app/views/layouts/_rails_default.html.erb`

```
<%= csrf_meta_tags %>
<%= stylesheet_link_tag    'application', media: 'all',
                           'data-turbolinks-track': 'reload' %>
<%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
```

`rails test`

```
Finished in 0.23913s
│5 tests, 9 assertions, 0 failures, 0 errors, 0 skips
```

### Section 5.2.2

##### 1) As suggested in Section 5.2.2, go through the steps to convert the footer CSS from Listing 5.17 to Listing 5.20 to SCSS by hand.

`app/assets/stylesheets/custom.scss`

```
@import "bootstrap-sprockets";
@import "bootstrap";

/* mixins, variables, etc. */

$gray-medium-light: #eaeaea;

/* universal */

body {
  padding-top: 60px;
}

section {
  overflow: auto;
}

textarea {
  resize: vertical;
}

.center {
  text-align: center;
  h1 {
    margin-bottom: 10px;
  }
}

/* typography */

h1, h2, h3, h4, h5, h6 {
  line-height: 1;
}

h1 {
  font-size: 3em;
  letter-spacing: -2px;
  margin-bottom: 30px;
  text-align: center;
}

h2 {
  font-size: 1.2em;
  letter-spacing: -1px;
  margin-bottom: 30px;
  text-align: center;
  font-weight: normal;
  color: $gray-light;
}

p {
  font-size: 1.1em;
  line-height: 1.7em;
}


/* header */

#logo {
  float: left;
  margin-right: 10px;
  font-size: 1.7em;
  color: white;
  text-transform: uppercase;
  letter-spacing: -1px;
  padding-top: 9px;
  font-weight: bold;
  &:hover {
    color: white;
    text-decoration: none;
  }
}

/* footer */

footer {
  margin-top: 45px;
  padding-top: 5px;
  border-top: 1px solid $gray-medium-light;
  color: $gray-light;
  a {
    color: $gray;
    &:hover {
      color: $gray-darker;
    }
  }
  small {
    float: left;
  }
  ul {
    float: right;
    list-style: none;
    li {
      float: left;
      margin-left: 15px;
    }
  }
}
```

### Section 5.3.2

##### 1) It’s possible to use a named route other than the default using the as: option. Drawing inspiration from this famous Far Side comic strip, change the route for the Help page to use helf (Listing 5.29).


`config/routes.rb`

```
Rails.application.routes.draw do
  root 'static_pages#home'
  get  '/help',    to: 'static_pages#help', as: 'helf'
  get  '/about',   to: 'static_pages#about'
  get  '/contact', to: 'static_pages#contact'
end
```

##### 2) Confirm that the tests are now red. Get them to green by updating the route in Listing 5.28.

```
ERROR["test_should_get_help", StaticPagesControllerTest, 0.07492133800406009]
 test_should_get_help#StaticPagesControllerTest (0.07s)
NameError:         NameError: undefined local variable or method `help_path' for #<StaticPagesControllerTest:0x00005641338877a8>
            test/controllers/static_pages_controller_test.rb:20:in `block in <class:StaticPagesControllerTest>'

  5/5: [======================================================================================================================================================================] 100% Time: 00:00:00, Time: 00:00:00

Finished in 0.27917s
5 tests, 7 assertions, 0 failures, 1 errors, 0 skips
```

`test/controllers/static_pages_controller_test.rb`
```
...
  test "should get help" do
    get helf_path
    assert_response :success
    assert_select "title", "Help | #{@base_title}"
  end
...
```

```
Finished in 0.26636s
5 tests, 9 assertions, 0 failures, 0 errors, 0 skips
```

##### 3) Revert the changes from these exercises using Undo.

`config/routes.rb`
```
Rails.application.routes.draw do
  root 'static_pages#home'
  get  '/help',    to: 'static_pages#help'
  get  '/about',   to: 'static_pages#about'
  get  '/contact', to: 'static_pages#contact'
end
```

`test/controllers/static_pages_controller_test.rb`
```
...
  test "should get help" do
    get help_path
    assert_response :success
    assert_select "title", "Help | #{@base_title}"
  end
...
```

### Section 5.3.3

##### 1) Update the layout links to use the helf route from Listing 5.29.


`config/routes.rb`

```
Rails.application.routes.draw do
  root 'static_pages#home'
  get  '/help',    to: 'static_pages#help', as: 'helf'
  get  '/about',   to: 'static_pages#about'
  get  '/contact', to: 'static_pages#contact'
end
```

`app/views/layouts/_header.html.erb`
```
<header class="navbar navbar-fixed-top navbar-inverse">
  <div class="container">
    <%= link_to "sample app", root_path, id: "logo" %>
    <nav>
      <ul class="nav navbar-nav navbar-right">
        <li><%= link_to "Home",    root_path %></li>
        <li><%= link_to "Help",    helf_path %></li>
        <li><%= link_to "Log in", '#' %></li>
      </ul>
    </nav>
  </div>
</header>
```

`test/controllers/static_pages_controller_test.rb`
```
...
  test "should get help" do
    get helf_path
    assert_response :success
    assert_select "title", "Help | #{@base_title}"
  end
...
```

##### 2) Revert the changes using Undo.


`config/routes.rb`

```
Rails.application.routes.draw do
  root 'static_pages#home'
  get  '/help',    to: 'static_pages#help'
  get  '/about',   to: 'static_pages#about'
  get  '/contact', to: 'static_pages#contact'
end
```

`app/views/layouts/_header.html.erb`
```
<header class="navbar navbar-fixed-top navbar-inverse">
  <div class="container">
    <%= link_to "sample app", root_path, id: "logo" %>
    <nav>
      <ul class="nav navbar-nav navbar-right">
        <li><%= link_to "Home",    root_path %></li>
        <li><%= link_to "Help",    help_path %></li>
        <li><%= link_to "Log in", '#' %></li>
      </ul>
    </nav>
  </div>
</header>
```

`test/controllers/static_pages_controller_test.rb`
```
...
  test "should get help" do
    get help_path
    assert_response :success
    assert_select "title", "Help | #{@base_title}"
  end
...
```

### Section 5.3.4

##### 1) In the footer partial, change about_path to contact_path and verify that the tests catch the error.

`app/views/layouts/_footer.html.erb`
```
<footer class="footer">
  <small>
    The <a href="http://www.railstutorial.org/">Ruby on Rails Tutorial</a>
    by <a href="http://www.michaelhartl.com/">Michael Hartl</a>
  </small>
  <nav>
    <ul>
      <li><%= link_to "About",   contact_path %></li>
      <li><%= link_to "Contact", contact_path %></li>
      <li><a href="http://news.railstutorial.org/">News</a></li>
    </ul>
  </nav>
</footer>
```

```
 FAIL["test_layout_links", SiteLayoutTest, 0.2623548789997585]
 test_layout_links#SiteLayoutTest (0.26s)
        Expected at least 1 element matching "a[href="/about"]", found 0..
        Expected 0 to be >= 1.
        test/integration/site_layout_test.rb:9:in `block in <class:SiteLayoutTest>'

  6/6: [======================================================================================================================================================================] 100% Time: 00:00:00, Time: 00:00:00

Finished in 0.26278s
6 tests, 13 assertions, 1 failures, 0 errors, 0 skips
```

##### 2) It’s convenient to use the full_title helper in the tests by including the Application helper into the test helper, as shown in Listing 5.35. We can then test for the right title using code like Listing 5.36. This is brittle, though, because now any typo in the base title (such as “Ruby on Rails Tutoial”) won’t be caught by the test suite. Fix this problem by writing a direct test of the full_title helper, which involves creating a file to test the application helper and then filling in the code indicated with FILL_IN in Listing 5.37. (Listing 5.37 uses assert_equal <expected>, <actual>, which verifies that the expected result matches the actual value when compared with the == operator.)

`test/helpers/application_helper_test.rb`

```
require 'test_helper'

class ApplicationHelperTest < ActionView::TestCase
  def setup
    @base_title = "Ruby on Rails Tutorial Sample App"
  end

  test "full title helper" do
    assert_equal full_title, @base_title
    assert_equal full_title("Help"), "Help | #{@base_title}"
  end
end
```

`rails test`

```
Finished in 0.24647s
7 tests, 17 assertions, 0 failures, 0 errors, 0 skips
```

### Section 5.4.1

##### 1) Per Table 5.1, change the route in Listing 5.41 to use signup_path instead of users_new_url.

`test/controllers/users_controller_test.rb`
```
require 'test_helper'

class UsersControllerTest < ActionDispatch::IntegrationTest
  test "should get new" do
    get signup_path
    assert_response :success
  end

end
```

##### 2) The route in the previous exercise doesn’t yet exist, so confirm that the tests are now red. (This is intended to help us get comfortable with the red/green flow of Test Driven Development (TDD, Box 3.3); we’ll get the tests back to green in Section 5.4.2.)
`rails test`

```
ERROR["test_should_get_new", UsersControllerTest, 0.27052570998785086]
 test_should_get_new#UsersControllerTest (0.27s)
NameError:         NameError: undefined local variable or method `signup_path' for #<UsersControllerTest:0x000055880d474a88>
            test/controllers/users_controller_test.rb:5:in `block in <class:UsersControllerTest>'

  8/8: [======================================================================================================================================================================] 100% Time: 00:00:00, Time: 00:00:00

Finished in 0.32516s
8 tests, 17 assertions, 0 failures, 1 errors, 0 skips
```

### Section 5.4.2

##### 1) If you didn’t solve the exercise in Section 5.4.1.1, change the test in Listing 5.41 to use the named route signup_path. Because of the route defined in Listing 5.43, this test should initially be green.
`test/controllers/users_controller_test.rb`
```
require 'test_helper'

class UsersControllerTest < ActionDispatch::IntegrationTest
  test "should get new" do
    get signup_path
    assert_response :success
  end

end
```

`rails test`
```
Finished in 0.25228s
8 tests, 18 assertions, 0 failures, 0 errors, 0 skips
```


##### 2) In order to verify the correctness of the test in the previous exercise, comment out the signup route to get to red, then uncomment to get to green.
`config/routes.rb`
```
Rails.application.routes.draw do
  root 'static_pages#home'
  get  '/help',    to: 'static_pages#help'
  get  '/about',   to: 'static_pages#about'
  get  '/contact', to: 'static_pages#contact'
  # get  '/signup',  to: 'users#new'
end
```

`rails test`
```
ERROR["test_should_get_new", UsersControllerTest, 0.08114261401351541]
 test_should_get_new#UsersControllerTest (0.08s)
NameError:         NameError: undefined local variable or method `signup_path' for #<UsersControllerTest:0x000056405de36770>
            test/controllers/users_controller_test.rb:5:in `block in <class:UsersControllerTest>'

ERROR["test_layout_links", SiteLayoutTest, 0.1776554319949355]
 test_layout_links#SiteLayoutTest (0.18s)
ActionView::Template::Error:         ActionView::Template::Error: undefined local variable or method `signup_path' for #<#<Class:0x000056405dc69d20>:0x000056405dcb3308>
            app/views/static_pages/home.html.erb:10:in `_app_views_static_pages_home_html_erb__2644147571442302136_47417225598280'
            test/integration/site_layout_test.rb:5:in `block in <class:SiteLayoutTest>'

ERROR["test_should_get_home", StaticPagesControllerTest, 0.21610007400158793]
 test_should_get_home#StaticPagesControllerTest (0.22s)
ActionView::Template::Error:         ActionView::Template::Error: undefined local variable or method `signup_path' for #<#<Class:0x000056405dc69d20>:0x000056405e2efa50>
            app/views/static_pages/home.html.erb:10:in `_app_views_static_pages_home_html_erb__2644147571442302136_47417225598280'
            test/controllers/static_pages_controller_test.rb:14:in `block in <class:StaticPagesControllerTest>'

ERROR["test_should_get_root", StaticPagesControllerTest, 0.3810501400148496]
 test_should_get_root#StaticPagesControllerTest (0.38s)
ActionView::Template::Error:         ActionView::Template::Error: undefined local variable or method `signup_path' for #<#<Class:0x000056405dc69d20>:0x00005640605b1890>
            app/views/static_pages/home.html.erb:10:in `_app_views_static_pages_home_html_erb__2644147571442302136_47417225598280'
            test/controllers/static_pages_controller_test.rb:9:in `block in <class:StaticPagesControllerTest>'

  8/8: [======================================================================================================================================================================] 100% Time: 00:00:00, Time: 00:00:00

Finished in 0.38302s
8 tests, 8 assertions, 0 failures, 4 errors, 0 skips
```

`config/routes.rb`
```
Rails.application.routes.draw do
  root 'static_pages#home'
  get  '/help',    to: 'static_pages#help'
  get  '/about',   to: 'static_pages#about'
  get  '/contact', to: 'static_pages#contact'
  get  '/signup',  to: 'users#new'
end
```

`rails test`
```
Finished in 0.27064s
8 tests, 18 assertions, 0 failures, 0 errors, 0 skips
```

##### 3) In the integration test from Listing 5.32, add code to visit the signup page using the get method and verify that the resulting page title is correct. Hint: Use the full_title helper as in Listing 5.36.

`test/integration/site_layout_test.rb`

```
...
  test "sign up page title" do
    get signup_path
    assert_select "title", full_title("Sign up")
  end
...
```

`rails test`
```
Finished in 0.25680s
10 tests, 19 assertions, 0 failures, 0 errors, 0 skips
```
