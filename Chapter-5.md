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

