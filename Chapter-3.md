### Section 3.1

##### 1) Confirm that Bitbucket renders the Markdown for the README in Listing 3.3 as HTML.

I'm not using Bitbucket, I'm using Github, but yes the Markdown is rendered as HTML.

```
<div id="readme" class="Box Box--condensed instapaper_body md">
    <div class="Box-header px-2 clearfix">
        <a href="/jhonndabi/dw5-sample-app/edit/master/README.md" class="Box-btn-octicon btn-octicon float-right" aria-label="Edit this file"><svg class="octicon octicon-pencil" viewBox="0 0 14 16" version="1.1" width="14" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M0 12v3h3l8-8-3-3-8 8zm3 2H1v-2h1v1h1v1zm10.3-9.3L12 6 9 3l1.3-1.3a.996.996 0 0 1 1.41 0l1.59 1.59c.39.39.39 1.02 0 1.41z"></path></svg></a>
        <h3 class="Box-title pr-3">
            <svg class="octicon octicon-book" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M3 5h4v1H3V5zm0 3h4V7H3v1zm0 2h4V9H3v1zm11-5h-4v1h4V5zm0 2h-4v1h4V7zm0 2h-4v1h4V9zm2-6v9c0 .55-.45 1-1 1H9.5l-1 1-1-1H2c-.55 0-1-.45-1-1V3c0-.55.45-1 1-1h5.5l1 1 1-1H15c.55 0 1 .45 1 1zm-8 .5L7.5 3H2v9h6V3.5zm7-.5H9.5l-.5.5V12h6V3z"></path></svg>
            README.md
        </h3>
    </div>
    <div class="Box-body p-6">
        <article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-dw5-sample-app" class="anchor" aria-hidden="true" href="#dw5-sample-app"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>dw5-sample-app</h1>
            <p>My solutions for the exercises on Chapters 3-14 proposed by <a href="https://www.railstutorial.org/book/" rel="nofollow">https://www.railstutorial.org/book/</a></p>
            <p><a href="https://calm-atoll-70059.herokuapp.com/" rel="nofollow">Heroku app</a></p>
            <p><a href="https://github.com/jhonndabi/dw5-sample-app/wiki">Exercises Solutions</a></p>
            <h1><a id="user-content-ruby-on-rails-tutorial-sample-application" class="anchor" aria-hidden="true" href="#ruby-on-rails-tutorial-sample-application"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Ruby on Rails Tutorial sample application</h1>
            <p>This is the sample application for
                <a href="http://www.railstutorial.org/" rel="nofollow"><em>Ruby on Rails Tutorial:
                    Learn Web Development with Rails</em></a>
                by <a href="http://www.michaelhartl.com/" rel="nofollow">Michael Hartl</a>.</p>
            <h2><a id="user-content-license" class="anchor" aria-hidden="true" href="#license"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>License</h2>
            <p>All source code in the <a href="http://railstutorial.org/" rel="nofollow">Ruby on Rails Tutorial</a>
                is available jointly under the MIT License and the Beerware License. See
                <a href="/jhonndabi/dw5-sample-app/blob/master/LICENSE.md">LICENSE.md</a> for details.</p>
            <h2><a id="user-content-getting-started" class="anchor" aria-hidden="true" href="#getting-started"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Getting started</h2>
            <p>To get started with the app, clone the repo and then install the needed gems:</p>
            <pre><code>$ bundle install --without production
</code></pre>
            <p>Next, migrate the database:</p>
            <pre><code>$ rails db:migrate
</code></pre>
            <p>Finally, run the test suite to verify that everything is working correctly:</p>
            <pre><code>$ rails test
</code></pre>
            <p>If the test suite passes, you'll be ready to run the app in a local server:</p>
            <pre><code>$ rails server
</code></pre>
            <p>For more information, see the
                <a href="http://www.railstutorial.org/book" rel="nofollow"><em>Ruby on Rails Tutorial</em> book</a>.</p>
        </article>
    </div>
</div>
```
##### 2) By visiting the root route on the production server, verify that the deployment to Heroku succeeded.

Yes, the deployment succeeded. The following content showed up on the screen.

`hello, world!`

### Section 3.2.1

##### 1) Generate a controller called Foo with actions bar and baz.

`rails generate controller Foo bar baz`

```
Running via Spring preloader in process 18912
      create  app/controllers/foo_controller.rb
       route  get 'foo/baz'
       route  get 'foo/bar'
      invoke  erb
      create    app/views/foo
      create    app/views/foo/bar.html.erb
      create    app/views/foo/baz.html.erb
      invoke  test_unit
      create    test/controllers/foo_controller_test.rb
      invoke  helper
      create    app/helpers/foo_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/foo.coffee
      invoke    scss
      create      app/assets/stylesheets/foo.scss
```

##### 2) By applying the techniques described in Box 3.1, destroy the Foo controller and its associated actions.

`rails destroy controller Foo bar baz`

```
Running via Spring preloader in process 19008
      remove  app/controllers/foo_controller.rb
       route  get 'foo/baz'
       route  get 'foo/bar'
      invoke  erb
      remove    app/views/foo
      remove    app/views/foo/bar.html.erb
      remove    app/views/foo/baz.html.erb
      invoke  test_unit
      remove    test/controllers/foo_controller_test.rb
      invoke  helper
      remove    app/helpers/foo_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      remove      app/assets/javascripts/foo.coffee
      invoke    scss
      remove      app/assets/stylesheets/foo.scss
```

### Section 3.4.2

##### 1) You may have noticed some repetition in the Static Pages controller test (Listing 3.24). In particular, the base title, “Ruby on Rails Tutorial Sample App”, is the same for every title test. Using the special function setup, which is automatically run before every test, verify that the tests in Listing 3.30 are still green. (Listing 3.30 uses an instance variable, seen briefly in Section 2.2.2 and covered further in Section 4.4.5, combined with string interpolation, which is covered further in Section 4.2.2.)

`test/controllers/static_pages_controller_test.rb`
```
require 'test_helper'

class StaticPagesControllerTest < ActionDispatch::IntegrationTest
  def setup
    @base_title = "Ruby on Rails Tutorial Sample App"
  end

  test "should get home" do
    get static_pages_home_url
    assert_response :success
    assert_select "title", "Home | #{@base_title}"
  end

  test "should get help" do
    get static_pages_help_url
    assert_response :success
    assert_select "title", "Help | #{@base_title}"
  end

  test "should get about" do
    get static_pages_about_url
    assert_response :success
    assert_select "title", "About | #{@base_title}"
  end
end
```

`rails test`

```
Running via Spring preloader in process 28219
Run options: --seed 22479

# Running:

...

Finished in 0.111859s, 26.8196 runs/s, 53.6391 assertions/s.

3 runs, 6 assertions, 0 failures, 0 errors, 0 skips
```

### Section 3.4.3

##### 1) Make a Contact page for the sample app.16 Following the model in Listing 3.15, first write a test for the existence of a page at the URL /static_pages/contact by testing for the title “Contact | Ruby on Rails Tutorial Sample App”. Get your test to pass by following the same steps as when making the About page in Section 3.3.3, including filling the Contact page with the content from Listing 3.40.

`test/controllers/static_pages_controller_test.rb`

```
...
  test "should get contact" do
    get static_pages_contact_url
    assert_response :success
    assert_select "title", "Contact | #{@base_title}"
  end
...
```
`rails test`
```
4 runs, 6 assertions, 0 failures, 1 errors, 0 skips
```
`app/views/static_pages/contact.html.erb`

```
<% provide(:title, "Contact") %>
<h1>Contact</h1>
<p>
  Contact the Ruby on Rails Tutorial about the sample app at the
  <a href="http://www.railstutorial.org/contact">contact page</a>.
</p>
```
`app/controllers/static_pages_controller.rb`
```
...
  def contact
  end
...
```
`config/routes.rb`
```
...
  get 'static_pages/contact'
...
```
`rails test`
```
4 runs, 8 assertions, 0 failures, 0 errors, 0 skips
```

### Section 3.4.4

##### 1) Adding the root route in Listing 3.41 leads to the creation of a Rails helper called root_url (in analogy with helpers like static_pages_home_url). By filling in the code marked FILL_IN in Listing 3.42, write a test for the root route.

`test/controllers/static_pages_controller_test.rb`
```
...
  test "should get root" do
    get root_url
    assert_response :success
  end
...
```

##### 2) Due to the code in Listing 3.41, the test in the previous exercise is already green. In such a case, it’s harder to be confident that we’re actually testing what we think we’re testing, so modify the code in Listing 3.41 by commenting out the root route to get to red (Listing 3.43). (We’ll talk more about Ruby comments in Section 4.2.1.) Then uncomment it (thereby restoring the original Listing 3.41) and verify that you get back to green.

`config/routes.rb`
```
...
  # root 'static_pages#home'
...
```
`rails test`
```
5 runs, 8 assertions, 0 failures, 1 errors, 0 skips
```
`config/routes.rb`
```
...
  root 'static_pages#home'
...
```
`rails test`
```
5 runs, 9 assertions, 0 failures, 0 errors, 0 skips
```

### Section 3.4.5

##### 1)
