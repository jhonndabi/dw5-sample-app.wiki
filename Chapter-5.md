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

### Section 5.3.1

##### 1)






### Section 5.4.1

##### 1)

